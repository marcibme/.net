# Senior .NET interjú: részletes felkészülési útmutató

Marci számára összeállítva: .NET platform, C#, memóriakezelés, ASP.NET Core, EF Core, nagy adatmennyiség, architektúra, elosztott rendszerek, system design.

## 1. A .NET platform alapjai

### 1.1 Mi a .NET?

A .NET egy fejlesztői platform, ami három fő részből áll:

- **Runtime (CLR, ma CoreCLR):** futtatja a kódot, végzi a JIT fordítást, a memóriakezelést (GC), a típusbiztonság ellenőrzését, a szálkezelést.
- **Base Class Library (BCL):** az alapkönyvtárak (`System.*`): gyűjtemények, I/O, hálózat, szálkezelés, JSON stb.
- **SDK és eszközök:** `dotnet` CLI, MSBuild, Roslyn (C# fordító), NuGet.

**A .NET családfa (gyakori interjúkérdés):**

| Név | Mi ez? |
| --- | --- |
| **.NET Framework** (1.0 – 4.8) | A régi, csak Windowson futó platform. Karbantartás alatt van, új funkciót nem kap. |
| **.NET Core** (1.0 – 3.1) | Platformfüggetlen, nyílt forrású újraírás. |
| **.NET 5+** (ma .NET 8, 9, 10…) | A Core és a Framework egyesítése, egyetlen platform. Évente jön új verzió, a páros verziók **LTS** (hosszú támogatású) kiadások. Az aktuális támogatási időszakot mindig ellenőrizd a hivatalos oldalon. |
| **.NET Standard** | API-specifikáció a különböző runtime-ok közötti megosztott könyvtárakhoz. Ma már a `net8.0` stb. célzása a javasolt, a Standard régi kód kompatibilitása miatt él. |
| **Mono / Xamarin / MAUI** | Mobil és cross-platform UI. |

**Mit érdemes tudni a Framework és a modern .NET közötti különbségről:** a modern .NET gyorsabb, kisebb, konténerbarát, side-by-side telepíthető (több verzió egy gépen), nincs GAC, nincs `web.config`/IIS-függőség (Kestrel a beépített webszerver), és minden új nyelvi funkció itt érkezik.

### 1.2 A kód útja: fordítástól a futásig

```
C# forráskód
   │  Roslyn fordító (build időben)
   ▼
Assembly (.dll / .exe) = IL (Intermediate Language) + metadata
   │  futáskor: CLR betölti, a JIT natív kóddá fordítja metódusonként
   ▼
Natív gépi kód → CPU
```

- **IL (CIL/MSIL):** processzor- és OS-független köztes kód. Ezért futhat ugyanaz a `.dll` Windowson, Linuxon, ARM-on.
- **Metadata:** típusok, metódusok, attribútumok leírása. Erre épül a reflection.
- **Assembly:** a telepítés/verziózás egysége (`.dll` vagy `.exe`), tartalmaz egy manifestet (név, verzió, függőségek).
- **JIT (Just-In-Time):** az első híváskor fordítja az adott metódus IL-jét natívra. Előny: az adott gépre optimalizál. Hátrány: lassabb indulás (warm-up).

**Tiered compilation (többszintű fordítás):**

1. **Tier 0:** gyors, kevéssé optimalizált fordítás, hogy az app gyorsan elinduljon.
2. **Tier 1:** a gyakran hívott ("forró") metódusokat később újrafordítja teljes optimalizálással.
3. **Dynamic PGO** (profile-guided optimization, a modern verziókban alapból): a futás közbeni mérések alapján még jobban optimalizál (pl. inlining, gyakori típusokra való specializálás).

**Más fordítási módok:**

- **ReadyToRun (R2R):** a build során előre generált natív kód az assemblyben, így gyorsabb az indulás. A JIT később mégis újrafordíthatja Tier 1-re.
- **NativeAOT:** teljesen natív, önálló bináris, nincs JIT és nincs runtime telepítés. Nagyon gyors indulás, kis memória, de korlátozások vannak (dinamikus kódgenerálás, a reflection erősen korlátozott, trimming-kompatibilis kód kell). Jó CLI eszközökhöz, serverless-hez, kis konténerekhez.
- **Trimming:** a publish során kidobja a nem használt kódot (kisebb méret), a reflection-nel elért típusokat jelölni kell.

#### A többszintű fordítás automatikus, vagy kell hozzá beállítás?

**Automatikus.** A tiered compilation .NET Core 3.0 óta alapból be van kapcsolva, semmit nem kell tenned. A runtime maga dönti el, mikor lép egy metódus Tier 0-ból Tier 1-be:

1. Első híváskor **Tier 0** (gyors JIT, kevés optimalizáció). A runtime közben számolja a hívásokat.
2. Ha egy metódust legalább kb. 30-szor meghívtak, egy háttérszál (rövid, \~100 ms-os késleltetéssel, hogy az indulás ne lassuljon) **Tier 1**-re újrafordítja teljes optimalizációval, és a hívások az új kódra mutatnak.
3. **OSR (On-Stack Replacement, .NET 7+):** ha egy hosszan futó **ciklus** van a metódusban, a futó ciklust is át tudja váltani optimalizált kódra, nem kell megvárni a következő hívást.
4. **Dynamic PGO (.NET 8-tól alapból):** a Tier 0 kód méri, melyik ág és melyik típus a gyakori, a Tier 1 ezekre specializál.

Beállítani akkor érdemes, ha szándékosan mást akarsz:

| Cél | Beállítás |
| --- | --- |
| Mindent azonnal teljesen optimalizáltan fordítson (lassabb indulás, nincs warm-up) | `<TieredCompilation>false</TieredCompilation>` a `.csproj`-ban, vagy `DOTNET_TieredCompilation=0` környezeti változó |
| PGO kikapcsolása | `<TieredPGO>false</TieredPGO>` / `DOTNET_TieredPGO=0` |
| Gyors indulás előre fordított kóddal | `<PublishReadyToRun>true</PublishReadyToRun>` publish-kor (runtime identifier kell) |
| Egy konkrét forró metódus legyen azonnal optimalizált | `[MethodImpl(MethodImplOptions.AggressiveOptimization)]` (kihagyja a tiering-et, PGO sincs rá) |
| Nincs JIT, nincs warm-up | NativeAOT: `<PublishAot>true</PublishAot>` |

**Gyakorlati következmény:** egy frissen indult szolgáltatás az első másodpercekben lassabb (warm-up). Ezért kell benchmarknál bemelegítés (BenchmarkDotNet ezt automatikusan kezeli), és ezért érdemes R2R-t vagy AOT-t használni rövid életű folyamatoknál (CLI, serverless). Az állandóan futó webszolgáltatásnál az alapértelmezett jó.

### 1.3 CTS, CLS, managed vs unmanaged

- **CTS (Common Type System):** a típusok közös szabályrendszere (értéktípus, referenciatípus, interfész, delegate…). Ezért használhat egy C# osztályt egy F# vagy VB.NET kód.
- **CLS (Common Language Specification):** a nyelvek közös részhalmaza, amit minden .NET nyelvnek támogatnia kell.
- **Managed kód:** a CLR felügyeli (GC, típusellenőrzés, kivételkezelés).
- **Unmanaged kód:** natív (C/C++), a CLR nem felügyeli. Hívása **P/Invoke**-kal (`[DllImport]` / `[LibraryImport]`) vagy COM interoppal. Az unmanaged erőforrásokat `SafeHandle`-lel és `IDisposable`-lel kell kezelni.

#### Mi a COM interop?

**COM (Component Object Model)** a Microsoft 1990-es évekből származó, nyelvfüggetlen bináris komponensmodellje. Egy COM objektumot **interfészeken** keresztül érsz el (`IUnknown`: `QueryInterface`, `AddRef`, `Release`), **GUID** azonosítja (CLSID, IID), a regisztrációja a Windows registry-ben van. Ma is ezen futnak az **Office automatizálás** (Excel, Word, Outlook), a régi ActiveX komponensek, a Windows Shell és a DirectX egy része.

**COM interop** = a .NET és a COM együttműködése:

- **.NET hív COM-ot:** a runtime egy **RCW-t (Runtime Callable Wrapper)** gyárt a COM objektum köré. Ez egy normál .NET objektumnak látszik, és a COM referenciaszámlálást kezeli. A típusinformációt a **Primary Interop Assembly (PIA)** vagy a típuskönyvtárból generált interop assembly adja, Office-hoz kényelmes a `dynamic` is.
- **COM hív .NET-et:** a .NET osztályt egy **CCW (COM Callable Wrapper)** teszi elérhetővé (`[ComVisible(true)]`, `[Guid(...)]`, regisztráció `regasm`-mel vagy registration-free manifesttel).
- **Apartment (szálmodell):** a COM komponensek STA vagy MTA apartmentet várnak, ezért UI-nál és Office automatizálásnál `[STAThread]` / STA szál kell.
- **Modern megoldás:** `ComWrappers` API és a `[GeneratedComInterface]` source generator (.NET 8), AOT-barát.
- **Csak Windows.**

```csharp
// Excel automatizálás COM interoppal (csak Windows)
var excel = new Microsoft.Office.Interop.Excel.Application();
try
{
    var wb = excel.Workbooks.Open(path);
    // ... munka ...
    wb.Close(false);
}
finally
{
    excel.Quit();
    Marshal.FinalReleaseComObject(excel);   // különben az EXCEL.EXE folyamat bent ragadhat
}
```

**Tipikus csapdák:** a COM objektumot **explicit el kell engedni** (`Marshal.ReleaseComObject` / `FinalReleaseComObject`), különben a háttérfolyamat életben marad (ez a COM "memory leak"-je). Szerveroldalon az Office automatizálás **nem támogatott** (Microsoft nem ajánlja), helyette Open XML SDK, ClosedXML vagy hasonló.

### 1.4 Build, restore, publish

**SDK-style projektfájl (`.csproj`):**

```xml
<Project Sdk="Microsoft.NET.Sdk.Web">
  <PropertyGroup>
    <TargetFramework>net8.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="Serilog.AspNetCore" Version="8.0.0" />
    <ProjectReference Include="..\Domain\Domain.csproj" />
  </ItemGroup>
</Project>
```

- **TFM (Target Framework Moniker):** `net8.0`, `net8.0-windows`, `netstandard2.0`. Egy projekt több célt is megadhat (`<TargetFrameworks>`), pl. library, amit régi és új app is használ.
- **NuGet:** csomagkezelő. A `dotnet restore` letölti a függőségeket (tranzitívakat is). **Central Package Management** (`Directory.Packages.props`): a verziók egy helyen, solution szinten.
- **`Directory.Build.props`:** közös beállítások az egész repóra (nullable, analyzerek, verzió).
- **`global.json`:** rögzíti az SDK verziót, hogy a csapat és a CI ugyanazt használja.
- **Roslyn analyzerek és source generatorok:** build időben elemzik és generálják a kódot (pl. `LoggerMessage`, `System.Text.Json` source generation, `LibraryImport`). Nincs futásidejű reflection költség.

**Fontos parancsok:**

| Parancs | Mit csinál |
| --- | --- |
| `dotnet restore` | NuGet csomagok visszaállítása |
| `dotnet build` | Fordítás (Debug alapból) |
| `dotnet run` | Build + indítás (fejlesztéshez) |
| `dotnet test` | Tesztek futtatása |
| `dotnet publish -c Release` | Telepíthető kimenet |
| `dotnet ef migrations add X` | EF migráció (EF eszköz) |

**Debug vs Release:** Release-ben optimalizál a fordító és a JIT, kevesebb debug információ. A teljesítménymérést mindig Release-ben végezd.

**Publish módok:**

- **Framework-dependent:** kicsi, a célgépen kell a runtime. Konténerben a runtime image adja.
- **Self-contained:** a runtime a csomag része, nem kell telepíteni, nagyobb méret.
- **Single-file:** egyetlen futtatható fájl.
- **Konténer:** `dotnet publish` + Dockerfile (multi-stage build: SDK image a buildhez, `aspnet` runtime image a futtatáshoz).

**Kimeneti fájlok:** `MyApp.dll` (a kód), `MyApp.deps.json` (függőségek), `MyApp.runtimeconfig.json` (runtime beállítások, pl. GC mód), `appsettings.json`.

### 1.5 Mi történik az indításkor?

1. A `dotnet MyApp.dll` (vagy az apphost) elindul, megkeresi a megfelelő runtime-ot a `runtimeconfig.json` alapján (host resolver: `hostfxr` → `hostpolicy`).
2. Betöltődik a CoreCLR, inicializálódik a GC és a thread pool.
3. A `Main` (vagy a top-level statements által generált belépési pont) fut.
4. ASP.NET Core esetén: `WebApplication.CreateBuilder` → konfiguráció, logging, DI konténer felépítése → `app.Run()` elindítja a **Kestrel** webszervert.

**Generic Host:** a közös alap a webes appokhoz és a worker service-ekhez is: konfiguráció (`appsettings.json`, környezeti változók, user secrets, Key Vault), logging, DI, `IHostedService`/`BackgroundService`, graceful shutdown.

**Konfiguráció sorrendje (az utolsó nyer):** `appsettings.json` → `appsettings.{Environment}.json` → user secrets (csak Development) → környezeti változók → parancssor. Titkokat sose a repóba: Azure Key Vault, user secrets, managed identity.

### 1.6 Assembly betöltés és reflection

- Az assemblyk **lazán** töltődnek be, az első használatkor.
- **AssemblyLoadContext:** izolált betöltési kontextus (pl. plugin rendszerek, unload).
- **Reflection:** futásidőben típusok, tagok vizsgálata és hívása (`typeof`, `GetMethod`, `Activator.CreateInstance`). Lassabb, és a trimming/AOT-tal gondot okozhat. Alternatíva: source generator, `Expression` tree, kompilált delegate-ek.
- **Attribútumok:** metadata kódhoz kötve (`[Authorize]`, `[HttpGet]`, saját attribútumok).

#### Mi a GAC?

A **GAC (Global Assembly Cache)** a **.NET Framework** gépszintű, közös assembly-tárolója (`C:\Windows\Microsoft.NET\assembly`). Ide **strong-named** assemblyket lehetett telepíteni (`gacutil`), hogy több alkalmazás ugyanazt a példányt használja, és egy gépen egyszerre több verzió is éljen (side-by-side). A strong name = név + verzió + kultúra + publikus kulcs token.

**Miért szűnt meg a modern .NET-ben?** A GAC gépszintű függőséget jelent: az app attól függ, mi van telepítve a gépen ("nálam működik"), a telepítéshez admin jog kell, a verziók ütközhetnek, a konténerekbe és a reprodukálható deploy-ba nem illik. A modern .NET alternatívái:

- **App-local deploy:** a függőségek az alkalmazás mappájában vannak (`.deps.json` írja le, mi kell).
- **Shared framework:** a `Microsoft.NETCore.App` verziózott, közös runtime mappában van (nem GAC).
- **NuGet cache:** `~/.nuget/packages` a letöltött csomagoknak.
- A strong name ma már nem biztonsági határ, csak azonosítás és verziózás.

#### Hogyan működik a source generator, és miért jobb a reflectionnél?

A **source generator** egy Roslyn fordítói bővítmény (`IIncrementalGenerator`), ami **fordítás közben** megkapja a kód szintaxisfáját és szemantikai modelljét, és **új C# forrásfájlokat ad hozzá**, amik a projekttel együtt fordulnak. Meglévő kódot nem módosít, csak hozzáad (ezért a célosztályok `partial`-ok).

**Működés lépésről lépésre:**

1. A generátor egy NuGet csomagban vagy projektreferenciában van (`OutputItemType="Analyzer"`, `netstandard2.0` target).
2. A fordító elindítja. A generátor **szűr** (pl. `ForAttributeWithMetadataName("MyApp.AutoMapAttribute")`: csak az attribútummal jelölt típusok érdekesek).
3. A szűrt elemekből **adatmodellt** épít (ez gyorsítótárazódik, csak változáskor számol újra: ezért "inkrementális").
4. `context.AddSource("Foo.g.cs", text)`: legenerálja a kódot, ami bekerül a fordításba. A kimenet megnézhető (`EmitCompilerGeneratedFiles`), és az IDE-ben is olvasható.

```csharp
// Te írod:
public partial class Validators
{
    [GeneratedRegex(@"^\d{4}-\d{2}$")]
    public static partial Regex YearMonth();   // a törzset a generátor írja buildkor
}
```

**Példák a keretrendszerben:** `[GeneratedRegex]`, `[LoggerMessage]`, `System.Text.Json` `JsonSerializerContext`, `[LibraryImport]` (P/Invoke), `[GeneratedComInterface]`, ASP.NET Core Minimal API és Razor, harmadik féltől Mapperly (objektumleképezés), strongly-typed ID-k.

**Miért jobb a reflectionnél:**

- **Nincs futásidejű költség:** a kód fordításkor kész, a JIT normál kódként optimalizálja. A reflection futásidőben keres tagot és hív delegate/`Invoke`-on keresztül (lassabb, allokál, boxol).
- **Hibák fordításkor** derülnek ki (diagnosztika), nem élesben.
- **Trimming- és NativeAOT-barát:** a futásidejű típuskeresés a trimmer és az AOT ellensége, a generált kód statikus és látható.
- **Gyorsabb indulás:** nincs reflection-bootstrap, nincs futásidejű kódgenerálás.
- **Debugolható és olvasható** a generált kód.

**Mit nem tud kiváltani:**

- Ami csak **futásidőben** derül ki: ismeretlen assembly betöltése (plugin, `Assembly.Load`), `Type.GetType(string)` egy konfigurációból jövő névvel, dinamikus proxyk, `dynamic`.
- **Meglévő kód módosítását:** a generátor csak hozzáad. Módosításhoz IL weaving (Fody) vagy az újabb `interceptor` szolgáltatás (kísérleti) kell.
- Futásidejű adat (pl. az éles adatbázis sémája) nem látszik neki, csak ami a fordításkor elérhető.
- Rosszul megírt generátor **lassítja a buildet és az IDE-t**, ezért determinisztikusnak és inkrementálisnak kell lennie.

**Röviden:** ami fordításkor ismert, azt source generatorral oldd meg, ami csak futáskor derül ki, ahhoz reflection kell.

## 2. Memóriakezelés

### 2.1 Stack és heap

|  | **Stack (verem)** | **Heap (halom)** |
| --- | --- | --- |
| Mit tárol | lokális változók, paraméterek, visszatérési címek, értéktípusok (ha lokálisak) | referenciatípusok objektumai |
| Élettartam | a metódus hívásáig (frame) | amíg elérhető (GC dönt) |
| Sebesség | nagyon gyors (mutató léptetése) | lassabb, GC-t terhel |
| Méret | kicsi (kb. 1 MB Windowson, Linuxon általában 8 MB a fő szálnál) | nagy |
| Hiba | `StackOverflowException` (végtelen rekurzió), nem elkapható, leállítja a folyamatot | `OutOfMemoryException` |
| Szálkezelés | szálanként külön | közös az egész folyamatban |

**Gyakori tévhit:** "az értéktípus mindig a stacken van, a referenciatípus a heapen." **Pontosabban:**

- Ha egy értéktípus egy **osztály mezője**, az az objektummal együtt a heapen van.
- **Tömb elemei**, ha értéktípus, a tömbön belül, a heapen vannak.
- **Boxing** esetén az értéktípus a heapre másolódik.
- Lambda/closure által elkapott lokális változó heap objektumba kerül.
- Async metódus lokális változói az állapotgép (heap vagy struct) mezőibe kerülnek.
- A referencia maga (a mutató) lehet a stacken, az objektum, amire mutat, a heapen.

```csharp
class Point3D { public int X, Y, Z; }   // referenciatípus: heap
struct Point2D { public int X, Y; }     // értéktípus

void Demo()
{
    int a = 5;                  // stack
    var p2 = new Point2D();     // stack (lokális struct)
    var p3 = new Point3D();     // a referencia a stacken, az objektum a heapen
    object boxed = a;           // boxing: az int egy új heap objektumba másolódik
}
```

### 2.2 Értéktípus vs referenciatípus

- **Értéktípus** (`int`, `bool`, `double`, `decimal`, `DateTime`, `Guid`, `struct`, `enum`): értékadáskor **másolódik**. Nem lehet `null` (kivéve `Nullable<T>` / `int?`).
- **Referenciatípus** (`class`, `string`, `interface`, `delegate`, tömbök, `record class`): értékadáskor a **referencia** másolódik, két változó ugyanarra az objektumra mutat.

```csharp
var a = new Point2D { X = 1 };
var b = a;  b.X = 99;           // a.X továbbra is 1 (másolat)

var c = new Point3D { X = 1 };
var d = c;  d.X = 99;           // c.X is 99 (ugyanaz az objektum)
```

**`string` speciális:** referenciatípus, de **immutable** (megváltoztathatatlan), és értékszerűen viselkedik (`==` az értéket hasonlítja). Minden módosítás új stringet hoz létre, ezért ciklusban `StringBuilder`. A string **interning** a azonos literálokat egy példányban tartja.

**Mikor `struct`?** Kicsi (nagyságrendileg ≤ 16 byte), immutable, egy logikai értéket reprezentál (pl. koordináta, pénzösszeg), sokat példányosítod. Nagy structot másolgatni drága, és boxing-ra is vigyázz. **`readonly struct`** biztosítja az immutabilitást és elkerüli a védekező másolatokat.

**Boxing/unboxing:** értéktípus → `object` vagy interfész konverzió heap allokációval jár. Ciklusban sok boxing nagy GC-terhelés. Elkerülés: generikusok (`List<int>`, nem `ArrayList`), generikus constraint, `struct` interfész implementációknál generikus metódus `where T : IFoo`.

#### Boxing részletesen: mi ez, miért van, mire jó?

**Mi történik?** Amikor egy értéktípust (`int`, `struct`, `enum`) `object`-be, `ValueType`-ba vagy egy általa implementált **interfészbe** konvertálsz, a runtime egy **új objektumot hoz létre a heapen**, és az érték **másolata** kerül bele (egy `int` boxa 64 biten kb. 24 bájt: objektumfejléc + method table mutató + az érték). **Unboxing**: típusellenőrzés, majd az érték visszamásolása. A box és az eredeti változó **független**.

```csharp
int i = 42;
object o = i;          // boxing: heap allokáció, az érték másolódik
i = 100;               // az o továbbra is 42
int j = (int)o;        // unboxing
long l = (long)o;      // InvalidCastException! Csak pontosan az eredeti típusra lehet unboxolni

var a = new ArrayList(); a.Add(1);       // boxing (nem generikus)
var b = new List<int>(); b.Add(1);       // nincs boxing
IComparable c = 5;                       // boxing (interfész)
int? n = 5; object on = n;               // a nullable boxa: ha van értéke, sima int box, ha nincs, null
```

**Miért van, mire jó?** A boxing a .NET **egységes típusrendszerének** ára: minden típus végső soron `object`, ezért egy `object` típusú helyen értéktípust is át lehet adni. Ezért működnek:

- a **nem generikus, régi API-k** (`ArrayList`, `Hashtable`, `string.Format(string, params object[])`, `Console.WriteLine("{0}", i)`),
- a **heterogén gyűjtemények** (`List<object>`, `Dictionary<string, object>`),
- a **reflection** (`MethodInfo.Invoke(obj, object[] args)`), `dynamic`,
- az **interfészen keresztüli hívás értéktípuson** (egy `struct` `IComparable`-ként kezelve),
- az értéktípus mint `object` kulcs/érték, `Equals(object)` és `GetHashCode` hívások.

A boxing tehát **nem teljesítmény-trükk, hanem kényelmi és kompatibilitási mechanizmus**, amit fel kell ismerned és szükség esetén ki kell kerülnöd. A generikusok éppen azért jöttek, hogy ne kelljen boxolni.

**Rejtett boxing, amire figyelj:** `string.Format` és a régi interpolált stringek `object` paraméterei, `struct` interfészként tárolva, struct kulcs `Dictionary`-ben ha nincs `IEquatable<T>` (az `Equals(object)` boxol), `enum.HasFlag` (régi runtime-okon), `List<T>` struct enumerátora ha `IEnumerable<T>`-ként járod be, lambda, ami értéktípust ad át `object`-ként.

**Elkerülés:** generikusok (`List<int>`), `IEquatable<T>` implementálása, generikus constraint (`where T : struct, IFoo`: a JIT külön kódot gyárt, nincs boxing), `ReadOnlySpan<char>` formázás, `record struct`. **Mérés:** BenchmarkDotNet `[MemoryDiagnoser]` (Allocated oszlop), a Roslyn `ClrHeapAllocationAnalyzer` jelzi a rejtett boxingot.

**Paraméterátadás:** alapból érték szerint (referenciatípusnál a referencia értéke). `ref` (olvasás + írás, inicializált változó kell), `out` (a hívott köteles beállítani), `in` (csak olvasható referencia, nagy structoknál másolás elkerülésére). **`ref struct`** (pl. `Span<T>`): csak a stacken élhet, nem kerülhet heapre (nem lehet osztály mezője, nem használható `async` metódusban és lambda closure-ben).

#### Paraméterátadás részletesen (`ref`, `out`, `in`)

**Alapszabály:** minden paraméter **érték szerint** adódik át, azaz másolódik.

- **Értéktípusnál** az érték másolata megy át, a hívott a másolatot módosítja.
- **Referenciatípusnál** a **referencia másolata** megy át: a hívott látja és módosíthatja ugyanazt az objektumot, de a hívó változóját átállítani nem tudja.

```csharp
void IncByValue(int x) { x++; }        // a másolatot növeli
void IncByRef(ref int x) { x++; }      // az eredeti változót növeli

int a = 1;
IncByValue(a);        // a == 1
IncByRef(ref a);      // a == 2  (a hívásnál is ki kell írni a ref-et)

class Person { public string Name = ""; }
void Rename(Person p)      { p.Name = "B"; }                    // látszik a hívónál (ugyanaz az objektum)
void Replace(Person p)     { p = new Person { Name = "C" }; }   // NEM látszik: csak a lokális referencia változott
void ReplaceRef(ref Person p) { p = new Person { Name = "C" }; } // látszik: a hívó változója is átáll
```

| Módosító | Inicializált kell hívás előtt? | A hívott írhatja? | Tipikus használat |
| --- | --- | --- | --- |
| (nincs) | igen | csak a másolatot | alap eset |
| `ref` | **igen** | **igen**, az eredetit | helyben módosítás, `Swap`, nagy struct szerkesztése másolás nélkül |
| `out` | nem | **köteles** minden ágon kitölteni | több visszatérési érték, `TryParse` minta |
| `in` | igen | **nem** (csak olvasható referencia) | nagy `readonly struct` átadása másolás nélkül |

**`ref`:** a hívott közvetlenül az eredeti változóval dolgozik.

```csharp
static void Swap(ref int x, ref int y) { (x, y) = (y, x); }

// ref return és ref local: referenciát adsz vissza egy tömbelemre
static ref int Find(int[] arr, int value)
{
    for (int i = 0; i < arr.Length; i++)
        if (arr[i] == value) return ref arr[i];
    throw new KeyNotFoundException();
}
ref int slot = ref Find(numbers, 5);
slot = 99;     // a tömb eleme változott, nem másolat
```

**`out`:** nem kell inicializálni, de a metódus köteles kiírni. Klasszikus a `TryParse` minta, ami a sikerességet adja vissza, az értéket `out`-ban:

```csharp
if (int.TryParse(input, out var n)) { /* n használható */ }
if (dict.TryGetValue(key, out _)) { }     // _ = eldobott (discard) kimenet
```

Új kódban több visszatérési értékhez inkább tuple vagy `record` való, az `out` főleg a `Try...` mintára marad.

**`in`:** csak olvasható hivatkozás, a hívott nem módosíthatja. A haszna a **másolás elkerülése nagy structoknál** (16 bájt fölött egy másolás már számít). **Csapda:** ha a struct nem `readonly struct`, a fordító **védekező másolatot** készít egy tag meghívásakor (hátha módosítaná), és ezzel elveszíted az előnyt, sőt lassabb is lehet. Ezért az `in` ide jön: `readonly struct` + `in`.

**Továbbiak, amiket érdemes ismerni:**

- **`params`:** változó számú argumentum (`void Log(params string[] parts)`), minden hívás tömböt allokál. C# 13/.NET 9-től `params ReadOnlySpan<T>` allokáció nélkül működik.
- **Opcionális és nevesített paraméter:** `void F(int a, int b = 5)`, `F(b: 1, a: 2)`. **Csapda:** az alapértelmezett érték **a hívó kódba fordul be**, ezért assemblyk között, ha a könyvtár megváltoztatja, a hívót újra kell fordítani.
- **`ref readonly`** (C# 12): csak olvasható referencia visszaadása/átadása.
- **`scoped`:** ref safety, jelzi, hogy a referencia nem szökhet ki a metódusból.

### 2.3 A Garbage Collector működése

A GC a **managed heap** automatikus takarítója. Alapelv: ami a **root**okból (stack lokálisok, statikus mezők, CPU regiszterek, GC handle-ök) nem érhető el, az szemét.

**Fázisok:** mark (megjelöli az elérhető objektumokat) → sweep/plan → **compact** (a túlélőket összetolja, a referenciákat frissíti). Az allokáció ezért gyors: a heap végén egy mutatót kell léptetni (bump pointer).

**Generációk:** a **generációs hipotézisre** épül: a legtöbb objektum hamar meghal.

- **Gen 0:** új objektumok. Gyakran és olcsón takarítódik.
- **Gen 1:** puffer a rövid és hosszú életű között.
- **Gen 2:** hosszú életű objektumok (cache, singletonok, statikus adatok). A teljes (Gen 2) GC drága, mert a teljes heapet vizsgálja.
- **LOH (Large Object Heap):** ≥ 85 000 byte. Logikailag Gen 2 része, alapból nem tömörítik (fragmentáció lehet). Nagy tömbök, nagy stringek, nagy `List<T>` belső tömbje.
- **POH (Pinned Object Heap, .NET 5+):** rögzített (pinned) objektumoknak, hogy ne akadályozzák a tömörítést.

#### POH (Pinned Object Heap): mi ez és mikor számít?

**Pinning (rögzítés):** a compacting GC mozgatja az objektumokat a heapen. Ha viszont **natív kód** kap rá mutatót (P/Invoke, I/O puffer, interop), a cím nem változhat meg a hívás alatt, ezért az objektumot **rögzíteni** kell (`fixed`, `GCHandle.Alloc(obj, GCHandleType.Pinned)`, `Memory<T>.Pin()`). A **rögzített objektum "lyukat" hagy** a heapen: a GC nem tud körülötte tömöríteni, **fragmentáció** alakul ki (különösen a Gen 0-ban, ahol sok a rövid életű objektum).

**A POH (.NET 5+)** egy külön terület kifejezetten olyan objektumoknak, amik **eleve rögzítettek és sosem mozdulnak**. Ide allokálva nem zavarják a Gen 0/1/2 tömörítését.

```csharp
// Hosszú életű puffer natív könyvtárnak: a POH-ra kerül, nem fragmentálja a normál heapet
byte[] buffer = GC.AllocateArray<byte>(64 * 1024, pinned: true);
// (GC.AllocateUninitializedArray<T>(..., pinned: true) is van, nullázás nélkül)

unsafe
{
    fixed (byte* p = buffer)      // a fixed itt is kell a mutatóhoz, de a puffer már nem akadályozza a GC-t
        NativeLib.Fill(p, buffer.Length);
}
```

**Mikor jó példák:**

- **Hosszú életű I/O pufferek** (socket, named pipe, Kestrel/hálózati pool-ok), amiket a natív réteg ismételten használ.
- **Interop** natív könyvtárakkal: kép- és videófeldolgozás, hardver/driver SDK, GPU puffer.
- **Pooling:** a poolozott pufferek (hosszú életűek, ismételten rögzítettek) természetes helye.

**Korlátok és szabályok:** csak olyan típus tömbje lehet, ami **nem tartalmaz referenciát** (pl. `byte[]`, `int[]`, blittable struct tömb). Rövid ideig tartó rögzítésre továbbra is a `fixed` elég. A POH-ra **hosszú életű** puffert érdemes tenni, mert a POH takarítása drágább (Gen 2-vel együtt történik).

**Interjús összefoglaló:** a POH azt oldja meg, hogy a natív interop miatt rögzített objektumok ne fragmentálják a normál heapet.

**GC módok:**

- **Workstation vs Server:** a Workstation egy heapet használ, alacsonyabb memória, jó desktopra/kis szolgáltatásra. A Server magonként külön heapet és GC szálat használ, nagyobb átviteli sebesség, több memória (webszerverek). Konténerben figyelj a CPU/memória limitekre.
- **Concurrent / Background GC:** a Gen 2 GC nagy része az alkalmazás szálaival párhuzamosan fut, rövidebb szünetek.
- **`GCSettings.LatencyMode`**, `GC.TryStartNoGCRegion`: speciális, késleltetés-érzékeny esetekre.
- **`GC.Collect()`:** gyakorlatilag soha ne hívd meg kézzel (kivéve teszt/mérés), mert elrontja a GC heurisztikáit.

**Stop-the-world:** a GC bizonyos fázisokban felfüggeszti az alkalmazás szálait (suspend). Ezért fontos az allokáció csökkentése: kevesebb GC, rövidebb szünetek.

**Finalizer:** az `~Class()` az objektum begyűjtése előtt fut a finalizer szálon. Az ilyen objektum túléli az első GC-t (a finalization queue-ba kerül), tehát drágább. Ezért: `IDisposable` + `GC.SuppressFinalize`, és ha csak lehet, `SafeHandle`.

#### Finalizer részletesen

- **Mi ez?** A `~Foo()` szintaxis a fordítóban egy `Finalize()` felülírássá alakul. **A GC hívja, nem te**, és nem determinisztikus: nem tudod, mikor fut, és nem is garantált (a .NET Core-ban folyamat leálláskor nem fut le).
- **Életciklus:**
  1. Létrehozáskor a finalizerrel rendelkező objektum bekerül a **finalization queue**-ba (ezért is lassabb az allokációja).
  2. Amikor a GC elérhetetlennek találja, **nem szabadítja fel**, hanem áttesszi az **f-reachable queue**-ba, vagyis újra "elérhetővé" teszi.
  3. Egy dedikált **finalizer szál** meghívja a finalizerét.
  4. Az objektum csak a **következő GC-nél** szabadul fel (és közben gyakran feljebb lépett generációban).

  Vagyis **minimum két GC-kör és promóció kell**, ezért drága. Ha a finalizer szál lassú vagy elakad, a finalizálandó objektumok felhalmozódnak (memóriaprobléma).
- **Mikor van rá szükség?** Szinte csak akkor, ha az osztály **közvetlenül natív erőforrást** (handle, natív memória) birtokol, és biztonsági hálót akarsz arra az esetre, ha valaki elfelejtette a `Dispose`-t. Modern kódban erre a `SafeHandle` való, nem a saját finalizer.
- **Mire figyelj a finalizerben:** a managed objektumok, amikre hivatkozol, **már lehet, hogy finalizálva vannak** (a sorrend nem definiált), ezért csak a saját natív erőforrásodat engedd el. Kivétel a finalizerben **leállítja a folyamatot**. Ne várj benne, ne zárolj, ne hívj lassú kódot.
- **`GC.SuppressFinalize(this)`:** a `Dispose()` végén hívd, így az objektum kikerül a finalization queue-ból, és nem fizeti meg a finalizer árát.

```csharp
public class NativeBuffer : IDisposable
{
    private IntPtr _ptr = Marshal.AllocHGlobal(1024);
    private bool _disposed;

    public void Dispose()
    {
        Dispose(true);
        GC.SuppressFinalize(this);        // már felszabadítottuk, a finalizer felesleges
    }

    protected virtual void Dispose(bool disposing)
    {
        if (_disposed) return;
        if (disposing) { /* managed erőforrások (más IDisposable-ök) felszabadítása */ }
        Marshal.FreeHGlobal(_ptr);         // unmanaged: mindig itt
        _ptr = IntPtr.Zero;
        _disposed = true;
    }

    ~NativeBuffer() => Dispose(false);     // biztonsági háló, csak ha elfelejtették a Dispose-t
}
```

**Interjús kérdés:** *"Miért drága a finalizer?"* Mert az objektum túléli az első GC-t (f-reachable queue), feljebb lép generációban, a finalizer szálon fut, és csak a következő GC-nél szabadul fel.

**Weak reference:** `WeakReference<T>`: nem tartja életben az objektumot, cache-eknél hasznos (de általában `MemoryCache` méretkorláttal jobb).

### 2.4 Allokáció-csökkentés és memóriahatékony technikák

- **`Span<T>` / `ReadOnlySpan<T>`:** másolás nélküli "ablak" tömbre, stringre, stackre. Pl. `text.AsSpan(0, 5)` nem allokál substringet.
- **`Memory<T>`:** mint a Span, de heapen is tárolható, `async`-ban használható.
- **`stackalloc`:** kis, ideiglenes puffer a stacken (`Span<byte> buf = stackalloc byte[256];`). Óvatosan, csak kicsi méretre.
- **`ArrayPool<T>` / `ObjectPool<T>`:** újrahasznosítás, lásd korábbi példa.
- **`ValueTask<T>`:** ha a művelet gyakran szinkron módon kész (cache találat), nem allokál `Task`-ot. Szabály: egyszer `await`-eld, ne tárold és ne várd meg többször.
- **`StringBuilder`, `string.Create`, interpolált string handlerek:** kevesebb köztes string.
- **Kerüld:** felesleges LINQ a forró úton, boxing, lambda closure forró ciklusban, `string` konkatenáció ciklusban, nagy objektumok gyakori allokálása.
- **`record struct`, `readonly struct`:** allokáció nélküli adathordozók.
- **Mérés:** BenchmarkDotNet (`[MemoryDiagnoser]`), `dotnet-counters`, `dotnet-trace`, `dotnet-gcdump`, PerfView, Visual Studio profiler, dotMemory.

#### Allokáció-csökkentő technikák részletesebben

A cél: **kevesebb objektum a heapen, kevesebb GC-munka**. Mindig a **forró úton** (sokszor hívott kód) érdemes, és csak mérés után.

| Technika | Mit old meg | Hogyan |
| --- | --- | --- |
| `Span<T>` / `ReadOnlySpan<T>` | felesleges másolatok (substring, tömbszelet) | "ablak" a meglévő memóriára, nem allokál |
| `stackalloc` | kis ideiglenes puffer heap nélkül | a stacken foglal, a metódus végén megszűnik |
| `ArrayPool<T>` / `ObjectPool<T>` | nagy vagy gyakran kért objektumok | kölcsönkérés és visszaadás, újrahasznosítás |
| `static` lambda | closure objektum | a lambda nem kap külső változót, nincs allokáció |
| `ValueTask<T>` | `Task` allokáció szinkron befejezésnél | struct, csak szükség esetén foglal |
| Előre méretezett gyűjtemény | átméretezés közbeni másolások | `new List<int>(count)` |
| `string.Create`, `StringBuilder`, interpolált string handler | köztes stringek | közvetlenül a célpufferbe ír |
| `struct` / `record struct` | kis adathordozó osztályok allokációja | értéktípus, a stacken vagy mezőben él |
| Újrahasznosított drága objektumok | `Regex`, `JsonSerializerOptions`, `HttpClient` | statikus/singleton, ne példányosítsd kérésenként |

```csharp
// Span: nincs Substring, nincs Split tömb
ReadOnlySpan<char> span = line;
int comma = span.IndexOf(',');
int id = int.Parse(span[..comma]);          // 0 allokáció

// stackalloc: kis puffer a stacken
Span<byte> buf = stackalloc byte[128];

// static lambda: nincs closure objektum
var active = items.Where(static x => x.Active);

// ValueTask: cache találatnál nincs Task allokáció
public ValueTask<User> GetAsync(int id) =>
    _cache.TryGetValue(id, out var u) ? new ValueTask<User>(u) : new ValueTask<User>(LoadAsync(id));

// ObjectPool: StringBuilder újrahasznosítása
var sb = _pool.Get();
try { sb.Append("..."); Use(sb.ToString()); }
finally { _pool.Return(sb); }
```

**Működési elvek, hogy érvelni tudj:**

- **Span:** egy `ref` mutató + hossz (ref struct), ezért tömbre, stringre, stackre, natív memóriára egyaránt mutathat, másolás nélkül. Nem kerülhet heapre.
- **stackalloc:** a stack frame-ben foglal, nagyon gyors, de a stack kicsi: csak pár száz bájt-kilobájt, változó méretnél korlátozd (`size <= 256 ? stackalloc : ArrayPool`).
- **Closure:** ha a lambda külső változót használ, a fordító egy osztályt generál a változóknak, és minden híváskor új delegate-et példányosíthat. A `static` lambda ezt megtiltja.
- **ValueTask szabályok:** csak egyszer `await`-eld, ne tárold és ne várd meg többször, ne használd `Task.WhenAll`-ban közvetlenül (előtte `.AsTask()`).
- **LINQ a forró úton:** minden lánc enumerátort és delegate-et allokál, ott sima `for`/`foreach` gyorsabb.
- **Ne optimalizálj mérés nélkül:** BenchmarkDotNet `[MemoryDiagnoser]`, `dotnet-counters` (allocation rate, GC collections), profiler allokáció nézet.

### 2.5 Memory leak összefoglaló

A leak .NET-ben mindig **elérhető, de már nem használt** objektumot jelent. A leggyakoribb okok: statikus gyűjtemény, event handler feliratkozás (`-=` hiánya), hosszú életű objektum által tartott closure, el nem dobott `IDisposable` (Timer, CancellationTokenSource), Singletonba beragadt Scoped szolgáltatás (captive dependency), túl hosszú életű `DbContext`, `HttpClient` hibás használata (példányosítás kérésenként → socket kimerülés; megoldás: `IHttpClientFactory` vagy singleton). Diagnosztika: növekvő Gen 2/LOH méret, `dotnet-dump analyze` → `dumpheap -stat`, `gcroot`, snapshot-összehasonlítás.

#### Memory leak példák és javításuk

```csharp
// 1) Esemény: a hosszú életű publisher életben tartja a feliratkozót
class Dashboard : IDisposable
{
    public Dashboard() => Bus.Changed += OnChanged;       // Bus statikus/singleton
    void OnChanged(object? s, EventArgs e) { }
    public void Dispose() => Bus.Changed -= OnChanged;     // javítás: leiratkozás
}

// 2) Korlát nélküli statikus cache
static readonly Dictionary<string, byte[]> Cache = new();  // csak nő
// javítás: MemoryCache SizeLimit + lejárat, vagy LRU

// 3) Timer: ha nem Dispose-oljuk, a callback és a hivatkozott objektumok élnek
var t = new Timer(_ => Work(), null, 0, 1000);
// javítás: using / Dispose, vagy hosting szolgáltatásba tenni

// 4) Closure hosszú életű objektumban
Singleton.Handlers.Add(() => Console.WriteLine(bigObject.Id));   // a lambda tartja a bigObject-et
// javítás: csak az Id-t kapja el (var id = bigObject.Id;), vagy töröld a handlert

// 5) Nem disposeolt CancellationTokenSource (főleg linked) és Task, ami sosem fejeződik be
var cts = CancellationTokenSource.CreateLinkedTokenSource(outer);   // using nélkül leak
```

**Mi nem klasszikus leak, de úgy viselkedik:**

- **LOH fragmentáció:** nincs elérhetetlen objektum, de a memória nem használható (lásd `ArrayPool`).
- **A GC nem adja vissza azonnal az OS-nek** a memóriát (a folyamat RSS-e magas marad), ez még nem leak. Leak = az **élő** heap (Gen 2) folyamatosan nő.
- **Unmanaged leak:** `Marshal.AllocHGlobal` felszabadítás nélkül, COM objektum `ReleaseComObject` nélkül, `HttpClient` példányonként (socket kimerülés).
- **Szálleak:** végtelen ideig élő, nem leállított háttérszál.
- **`ThreadLocal<T>` / `AsyncLocal<T>`** hosszú életű szálon, nagy objektummal.

**Diagnosztika lépésről lépésre:**

1. `dotnet-counters monitor` (`gc-heap-size`, `gen-2-gc-count`): nő-e a Gen 2 / LOH méret a terhelés után is?
2. Két **gcdump/dump** (`dotnet-gcdump collect`, `dotnet-dump collect`) különböző időpontban.
3. Összehasonlítás: melyik típusból nő a példányszám (`dumpheap -stat`, vagy Visual Studio memory snapshot diff)?
4. **GC root útvonal** (`gcroot <cím>`): ki tartja életben? Itt derül ki a statikus lista, az esemény vagy a closure.

### 2.6 Szálak, párhuzamosság, szinkronizáció (háttér)

- **Thread (szál):** OS szintű végrehajtási egység, drága (stack, kontextusváltás). **Thread pool:** előre létrehozott szálak, amik a sorba tett munkát végzik. A pool dinamikusan állítja a szálszámot, de **thread pool starvation** alakul ki, ha sok szál blokkol (`.Result`, szinkron I/O) → a kérések sorban állnak. Tünet: alacsony CPU, mégis lassú API.
- **`Task`:** egy aszinkron művelet reprezentációja (eredmény vagy hiba később). **`Task.WhenAll`** párhuzamosan vár, **`Task.WhenAny`** az elsőre. `Parallel.ForEachAsync` korlátozott párhuzamossággal (`MaxDegreeOfParallelism`).
- **Race condition:** több szál ugyanazt az állapotot módosítja szinkronizáció nélkül.

```csharp
// Hibás: nem atomi
counter++;
// Helyes
Interlocked.Increment(ref counter);
```

- **Eszközök:** `lock` (`Monitor`; ne használj `await`-et benne, és ne lockolj `this`-re/`string`-re/publikus objektumra), `SemaphoreSlim` (async-barát, `WaitAsync`), `ReaderWriterLockSlim`, `Interlocked`, `volatile`, `ConcurrentDictionary<,>` (`GetOrAdd` factory-ja többször is lefuthat!), `ConcurrentQueue<T>`, `Channel<T>` (producer/consumer), `Lazy<T>`, `AsyncLocal<T>`.
- **Deadlock:** két szál egymásra vár (lock sorrend inverzió; vagy `.Result` + SynchronizationContext). Megelőzés: egységes lock sorrend, timeout, async végig.
- **Memory model:** a CPU és a fordító átrendezheti az utasításokat. A `lock`, `Interlocked` és `volatile` memóriakorlátot ad. A `Lazy<T>` és a statikus inicializálás szálbiztos.
- **`CancellationToken`:** kooperatív megszakítás. Add át mindenhol (a `HttpContext.RequestAborted` is ilyen), `OperationCanceledException`-t ne nyeld le.
- **Az `async` állapotgép:** a fordító az `async` metódust állapotgéppé alakítja. Minden `await` egy lehetséges felfüggesztési pont, a lokális változók az állapotgép mezői. A folytatást a `SynchronizationContext`/`TaskScheduler` ütemezi.

#### A szinkronizációs eszközök: mire jók és hogyan működnek?

| Eszköz | Mire jó | Hogyan működik |
| --- | --- | --- |
| `lock` / `Monitor` | egy kódrészlet kizárólagos futtatása (kritikus szakasz) | `lock (obj)` = `Monitor.Enter/Exit` `try/finally`-vel. Az objektum fejlécében van a zár állapota. Először rövid ideig pörög (spin), majd az OS-nek ad át várakozást. **Reentrant**: ugyanaz a szál újra beléphet. |
| `SemaphoreSlim` | max. N párhuzamos belépés, **async-barát** zár | belső számláló: `Wait/WaitAsync` csökkenti, `Release` növeli. Ha 0, a hívó vár (a `WaitAsync` szálblokkolás nélkül). `new SemaphoreSlim(1,1)` = async mutex |
| `ReaderWriterLockSlim` | sok olvasó, kevés író | több olvasó egyszerre, író kizárólagosan. Csak akkor éri meg, ha az olvasás hosszabb és az olvasás/írás arány nagy |
| `Mutex` | folyamatok közötti kizárás | OS szintű névvel ellátott objektum, lassabb |
| `Interlocked` | atomi számláló, flag, **lock-free** algoritmus | CPU atomi utasítások (`lock xadd`, `cmpxchg`). `CompareExchange` = CAS: "állítsd át, ha még mindig X" |
| `volatile` / `Volatile.Read/Write` | a másik szál lássa az írást | nem atomi! Memória-sorrendet ad (acquire/release), megakadályozza, hogy a JIT/CPU regiszterben cache-eljen vagy átrendezzen |
| `ConcurrentDictionary` | szálbiztos szótár | **striped locking**: több belső zár, kulcs-hash szerint osztva. Az olvasás lock-mentes |
| `ConcurrentQueue/Stack/Bag` | szálbiztos gyűjtemény | lock-free, CAS-alapú, szegmentált láncolt lista |
| `Channel<T>` | producer/consumer sor, **async** | bounded (korlátos, backpressure) vagy unbounded. `WriteAsync`, `ReadAllAsync()` |
| `AsyncLocal<T>` | "ambient" érték az async hívásláncon át | az `ExecutionContext` részeként követi a folyamatot `await`-eken át (pl. correlation ID) |
| `TaskCompletionSource<T>` | kézzel teljesített `Task` | callback/esemény alapú API-t `await`-elhetővé tesz |

```csharp
// lock: kritikus szakasz (ne tegyél bele await-et!)
lock (_gate) { _balance += amount; }

// SemaphoreSlim: max 5 párhuzamos hívás
await _sem.WaitAsync(ct);
try { await CallApiAsync(); }
finally { _sem.Release(); }

// Interlocked CAS: lock nélküli maximum frissítés
int cur;
do { cur = _max; if (value <= cur) break; }
while (Interlocked.CompareExchange(ref _max, value, cur) != cur);

// Channel: egy termelő, egy fogyasztó, backpressure-rel
var ch = Channel.CreateBounded<Job>(100);
_ = Task.Run(async () => { await foreach (var j in ch.Reader.ReadAllAsync()) await Handle(j); });
await ch.Writer.WriteAsync(new Job());
```

**Fontos szabályok:**

- **`lock` + `await` tilos:** a folytatás másik szálon futhat, a zárat viszont csak az a szál engedheti el, amelyik megszerezte. Aszinkron kódban `SemaphoreSlim`.
- Ne lockolj `this`-re, `typeof`-ra vagy stringre (kívülről is elérhető, deadlock veszély). Használj privát `readonly object` mezőt, .NET 9-től `System.Threading.Lock` típust.
- **`volatile` nem `lock`:** a `volatile int x; x++;` nem atomi, ahhoz `Interlocked` kell.
- A `ConcurrentDictionary.GetOrAdd(key, factory)` **factory-ja többször is lefuthat** versenyhelyzetben (csak egy eredmény kerül be). Ha a factory drága vagy mellékhatásos, tedd `Lazy<T>`-be.
- Elsőként mindig a **legegyszerűbb** eszközt válaszd (immutable adat, `lock`), a lock-free kód nehezen helyes.

#### Mi a `Lazy<T>` és hogyan működik?

A `Lazy<T>` **késleltetett inicializálás**: az érték csak az első `.Value` olvasásakor jön létre, onnantól gyorsítótárazott. Hasznos drága, esetleg soha nem használt objektumnál, és szálbiztos singleton létrehozásához.

- **Belül:** tárolja a gyártó függvényt (`Func<T>`), az állapotot és az értéket. Az első `.Value` meghívja a függvényt, elmenti az eredményt, a függvényt eldobja (felszabadítja a hivatkozásait), `IsValueCreated` igaz lesz.
- **Szálbiztonsági módok (`LazyThreadSafetyMode`):**
  - `ExecutionAndPublication` (**alapértelmezett**): zárral védett, a gyártó függvény **pontosan egyszer** fut. Ha kivételt dob, a kivétel **gyorsítótárazódik** és minden `.Value` ugyanazt dobja.
  - `PublicationOnly`: több szál is futtathatja a gyártót, **az első befejezett eredmény nyer**, a többit eldobja. Kivételt nem cache-el.
  - `None`: nem szálbiztos, a leggyorsabb, csak egy szálon.
- **Csapdák:** ha a gyártó (közvetve) saját magát kéri (`.Value` rekurzió), `InvalidOperationException` jön. Az értéke az első létrehozás után nem frissül.

```csharp
// szálbiztos, lusta singleton
private static readonly Lazy<ExpensiveService> _instance = new(() => new ExpensiveService());
public static ExpensiveService Instance => _instance.Value;

// ConcurrentDictionary + Lazy: a drága gyártó garantáltan egyszer fut kulcsonként
var cache = new ConcurrentDictionary<string, Lazy<Task<Data>>>();
var data = await cache.GetOrAdd(key, k => new Lazy<Task<Data>>(() => LoadAsync(k))).Value;
```

DI-ban az `AddSingleton` már szálbiztos és lusta módon példányosít (az első kérésnél), a `Lazy<T>` inkább statikus mezőknél, belső gyorsítótáraknál és körkörös függőség feloldásánál hasznos.

#### Mi az állapotgép (state machine)?

Általánosan: **véges állapotú gép** = állapotok halmaza + átmenetek. Az aktuális állapot és egy bemenet határozza meg a következő állapotot (pl. rendelés: `New → Paid → Shipped`). Ez a **State pattern** is, és erre épülnek az explicit workflow-k (Stateless könyvtár, MassTransit saga).

**A C# fordító is állapotgépet generál** az `async` és a `yield return` metódusokból. Miért? Mert a metódusnak **fel kell tudnia függeszteni magát**, és később onnan folytatni, ahol abbahagyta, a lokális változóival együtt, anélkül, hogy szálat tartana.

- A lokális változók és a paraméterek az állapotgép **mezőivé** válnak.
- Egy `int _state` mező jelzi, melyik `await` pontnál tart (-1 = fut/kezdet, 0..n = melyik `await`-nél áll).
- A `MoveNext()` metódus egy nagy `switch`, ami az állapot szerint a megfelelő pontra ugrik.
- **Futás:** az első `MoveNext` az első `await`-ig fut. Ha a várt művelet **még nem kész** (`IsCompleted == false`), az állapot elmentődik, a folytatás (a `MoveNext`) beregisztrálódik a műveletre (`AwaitUnsafeOnCompleted`), és a metódus **visszatér**: a szál szabad. Amikor a művelet kész, valaki újra meghívja a `MoveNext`-et, a `switch` az `await` utáni pontra ugrik. Ha már kész volt, nincs felfüggesztés, a metódus végigfut.
- A **builder** (`AsyncTaskMethodBuilder`) hozza létre a visszaadott `Task`-ot, és `SetResult` / `SetException` teljesíti.
- **Release módban az állapotgép `struct`**, így ha a metódus szinkron fejeződik be, nincs heap allokáció. Csak felfüggesztéskor kerül a heapre (box). Ezért olcsó egy gyorsan befejeződő async hívás, és ezért van értelme a `ValueTask`-nak.

```csharp
// Amit írsz:
async Task<int> GetLengthAsync(string url)
{
    var s = await _http.GetStringAsync(url);
    return s.Length;
}

// Amit a fordító nagyjából generál (erősen egyszerűsítve):
struct GetLengthAsyncSM : IAsyncStateMachine
{
    public int _state;                                  // hol tartunk
    public AsyncTaskMethodBuilder<int> _builder;
    public string url; public Program _this;            // paraméterek és this mezőként
    private TaskAwaiter<string> _awaiter;

    public void MoveNext()
    {
        try
        {
            string s;
            if (_state == 0) { s = _awaiter.GetResult(); goto after; }   // folytatás
            _awaiter = _this._http.GetStringAsync(url).GetAwaiter();
            if (!_awaiter.IsCompleted)
            {
                _state = 0;                                              // elmentjük a helyet
                _builder.AwaitUnsafeOnCompleted(ref _awaiter, ref this);  // "hívd a MoveNext-et, ha kész"
                return;                                                  // a szál szabad
            }
            s = _awaiter.GetResult();
        after:
            _builder.SetResult(s.Length);
        }
        catch (Exception ex) { _builder.SetException(ex); }
    }
}
```

**Hogyan nézheted meg?** SharpLab.io (a lowered C# kódot mutatja), ILSpy (az "async" dekompilálás kikapcsolásával). A `yield return` iterátor ugyanígy állapotgép (`IEnumerator<T>.MoveNext`), csak a felfüggesztés a következő `foreach` lépésnél történik.

**Interjús válasz:** "Az `async` metódus egy fordító által generált állapotgép: a lokálisok mezők, egy állapotváltozó jelzi az `await` pontot, a `MoveNext` onnan folytat, ahol abbahagyta. Felfüggesztéskor nem tart szálat, kész állapotnál nincs allokáció."

## 3. A C# nyelv és kapcsolata a .NET-tel

### 3.1 Hogyan kapcsolódik a C# és a .NET?

- A **C#** egy programozási nyelv, a **.NET** a platform, amin fut. A C# kódot a Roslyn IL-re fordítja, a CLR futtatja. Ugyanezt a platformot használja az F# és a VB.NET is.
- A nyelv és a runtime verziói párhuzamosan haladnak (az új .NET verzió az új C# verziót hozza, pl. a .NET 8 a C# 12-t). A nyelvi szolgáltatások egy része csak a fordítón múlik (pl. `var`, `record` szintaxis), más részük runtime támogatást igényel (pl. `Span<T>`, `static abstract` interfésztagok).
- A C# **erősen típusos**, **statikusan típusellenőrzött**, **objektumorientált** és egyre inkább **multiparadigmás** (funkcionális elemek: lambda, LINQ, pattern matching, immutable `record`-ok).
- **Managed** nyelv: a memóriát a GC kezeli, nincs mutatóaritmetika (kivéve `unsafe` blokk).

#### Mit jelent, hogy a C# multiparadigmás?

A **programozási paradigma** a kód megfogalmazásának stílusa, gondolkodásmódja. A C# nem köti ki magát egyetlen mellett, hanem **többet is támogat egyszerre**, és ugyanabban a programban keverheted őket:

| Paradigma | Mit jelent | C# eszközei |
| --- | --- | --- |
| **Imperatív / procedurális** | lépésről lépésre utasítások, állapotváltozás | `for`, `if`, változók, metódusok |
| **Objektumorientált** | az adat és a viselkedés objektumokba szervezve | osztály, öröklés, interfész, polimorfizmus |
| **Funkcionális** | függvények mint értékek, immutabilitás, mellékhatás-mentesség | lambda, delegate, LINQ, `record`, `with`, pattern matching, kifejezés-alapú tagok |
| **Deklaratív** | azt mondod meg, *mit* akarsz, nem azt, *hogyan* | LINQ, attribútumok |
| **Generikus** | típusfüggetlen, újrahasznosítható kód | generics, constraint-ek, generic math |
| **Eseményvezérelt / aszinkron** | események és várakozás | `event`, `async/await`, `IObservable<T>` |

```csharp
// Ugyanaz a feladat két stílusban: a páros számok négyzetének összege

// Imperatív: hogyan
int sum = 0;
foreach (var n in numbers)
    if (n % 2 == 0) sum += n * n;

// Funkcionális/deklaratív (LINQ): mit
int sum2 = numbers.Where(n => n % 2 == 0).Sum(n => n * n);
```

**Haszna:** mindig a problémához illő eszközt választhatod (OOP a domain-modellhez, funkcionális stílus az adatátalakításhoz). **Ára:** nincs egyetlen "helyes" stílus, ezért a csapatnak konvenciókat kell tartania.

### 3.2 Típusrendszer

| Kategória | Példák | Megjegyzés |
| --- | --- | --- |
| Értéktípusok | `int`, `long`, `double`, `decimal`, `bool`, `char`, `DateTime`, `Guid`, `struct`, `enum` | másolódik, nem lehet `null` |
| Referenciatípusok | `class`, `string`, `interface`, `delegate`, tömb, `record` | referencia másolódik |
| Nullable értéktípus | `int?` = `Nullable<int>` | értéktípus + `HasValue` |
| Pointer | `int*` | csak `unsafe` |
| `dynamic` |  | fordításkor nincs típusellenőrzés, futásidőben oldódik fel (DLR) |

- **`decimal`** pénzügyi számításra (pontos tizedes), a `double`/`float` bináris, kerekítési hibás (`0.1 + 0.2 != 0.3`).
- **`const` vs `readonly`:** a `const` fordítási idejű konstans (be van égetve a hívó kódba, assemblyk között verziózási csapda). A `readonly` mező futásidőben, a konstruktorban állítható. `static readonly` a biztonságosabb választás nem-primitív értékekre.
- **`var`:** fordítási idejű típuskövetkeztetés, nem dinamikus. **`dynamic`** viszont igen.
- **`object`:** minden típus őse. `ToString()`, `Equals()`, `GetHashCode()`, `GetType()`.

#### Miért pontatlan a `double` és a `float`, és miért pontos a `decimal`?

**A `float` és a `double` bináris lebegőpontos szám (IEEE 754):** az érték = előjel × mantissza × 2^kitevő. Egy törtet **csak akkor lehet pontosan tárolni, ha a nevezője 2 hatványa** (0,5 = 1/2, 0,25 = 1/4). A **0,1 = 1/10** binárisan végtelen ismétlődő tört (0,000110011001100...), ezért a gép **kerekítve** tárolja, és minden művelettel a hibák halmozódhatnak.

|  | `float` | `double` | `decimal` |
| --- | --- | --- | --- |
| Méret | 32 bit | 64 bit | 128 bit |
| Ábrázolás | bináris (2^kitevő) | bináris (2^kitevő) | **decimális** (egész × 10^-skála) |
| Pontosság | kb. 7 jegy | kb. 15-17 jegy | 28-29 jegy |
| Sebesség | leggyorsabb (hardveres) | gyors (hardveres) | **lassabb** (szoftveres) |
| Tartomány | kb. ±3,4e38 | kb. ±1,8e308 | kb. ±7,9e28 |
| Használat | grafika, játék, ML | tudomány, mérés, általános | **pénz, árak, számlázás** |

```csharp
Console.WriteLine(0.1 + 0.2);            // 0,30000000000000004
Console.WriteLine(0.1 + 0.2 == 0.3);     // False
Console.WriteLine(0.1m + 0.2m == 0.3m);  // True

bool Near(double a, double b) => Math.Abs(a - b) < 1e-9;   // double összehasonlítás tűréssel
```

**Miért pontos a `decimal`?** Az értéket **96 bites egészként és egy 10-es hatványú skálázóként** tárolja (0,1 = 1 × 10^-1). Mivel az emberi (decimális) törtek 10 hatványai szerint épülnek fel, a 0,1 és a 0,01 **pontosan** ábrázolható. Ezért ad a pénzügyi számítás helyes eredményt. **De:** az 1/3 itt sem pontos (28 jegyre kerekítve tárolódik), és lassabb, nagyobb a memóriaigénye.

**Egyéb tudnivalók:** a `double` ismer `NaN`-t, `±Infinity`-t és negatív nullát, és `NaN != NaN` (ellenőrzés: `double.IsNaN`). A `decimal` alapértelmezett kerekítése **bankári** (`MidpointRounding.ToEven`: 2,5 → 2), pénznél gyakran `AwayFromZero` kell (`Math.Round(x, 2, MidpointRounding.AwayFromZero)`). **Szabály:** pénznél `decimal` (vagy a legkisebb egység egészben tárolva, pl. fillér `long`-ként), mérésnél, tudományos és grafikai számításnál `double`/`float`.

#### `const`, `static readonly` és a "primitív" fogalma

**Mit jelent a primitív érték?** A köznyelvben a nyelvbe beépített, kulcsszóval jelölt egyszerű típusok (`int`, `long`, `double`, `bool`, `char`, `byte`, ...). A CLR szigorúbban fogalmaz: *primitív* típus az, amit az IL natívan ismer (`bool`, `byte`, `sbyte`, `short`, `ushort`, `int`, `uint`, `long`, `ulong`, `char`, `float`, `double`, `nint`, `nuint`). Ellenőrzés: `typeof(int).IsPrimitive` igaz, a `decimal` és a `string` viszont **nem** primitív a CLR szerint (a C# mégis lehetővé teszi, hogy `const` legyen). A `const` megengedett típusai: számok (a `decimal` is), `bool`, `char`, `string`, `enum`, és `null` referencia.

**A `const` verziócsapdája (assemblyk között).** A `const` értékét a fordító **behelyettesíti a használat helyére**, az IL-be beég, futásidőben nincs hivatkozás a mezőre.

```csharp
// MyLib.dll v1
public class Limits { public const int MaxItems = 10; }

// MyApp.dll
if (count > Limits.MaxItems) { ... }     // a fordító a 10-et égeti bele az IL-be
```

Ha a könyvtárat átírod `MaxItems = 20`-ra és **csak a MyLib.dll-t cseréled le**, a MyApp **továbbra is 10-zel dolgozik**, amíg újra nem fordítod. Ez egy klasszikus, nehezen megtalálható hiba. Megoldás: `public static readonly int MaxItems = 10;` vagy property, mert annak az értékét **futásidőben olvassa** a hívó.

**Miért jobb a `static readonly` nem primitív értékre?**

- A `const` csak fordítási idejű konstans lehet. `DateTime`, `TimeSpan`, `Regex`, `List<T>`, saját osztály/struct nem lehet `const`, mert nincs fordításkor kiszámítható literálja.
- A `static readonly` **bármilyen típus**, a statikus inicializálóban vagy konstruktorban egyszer, futásidőben kap értéket, szálbiztosan.
- **Vigyázat:** a `readonly` csak a **hivatkozást** rögzíti, az objektum tartalma módosítható. Egy `static readonly List<string>` elemei változtathatók! Valódi változtathatatlansághoz `ImmutableArray<T>`, `FrozenSet<T>` vagy `IReadOnlyList<T>` kell.

**És primitívre?** Ott a `const` is jó, és bizonyos helyeken kötelező (`switch case` címke, attribútum argumentum, opcionális paraméter alapértéke, `const` kifejezés). A `static readonly` primitívnél is működik, és a JIT a Tier 1 kódban gyakorlatilag konstansként kezeli, de az előbbi helyeken nem használható. **Gyakorlati szabály:** privát/belső, soha nem változó primitív (matematikai konstans, protokoll-érték): `const`. **Publikus, assemblyk között megosztott, vagy később változhat:** `static readonly` (vagy konfiguráció).

### 3.3 Nullable reference types (NRT)

A `<Nullable>enable</Nullable>` mellett a fordító figyelmeztet, ha lehetséges `null` hivatkozást dereferálsz. `string` = nem lehet null, `string?` = lehet. Ez fordítási idejű segítség, **futásidőben nincs kényszerítés**. Operátorok: `?.` (null-conditional), `??` (null-coalescing), `??=`, `!` (null-forgiving, csak ha biztos vagy benne). Védelem: `ArgumentNullException.ThrowIfNull(x)`.

#### Hogyan működnek az NRT operátorok?

Az NRT **fordítási idejű** funkció: a `string?` csak metaadat (`[Nullable]` attribútum), futásidőben ugyanaz a `string`. A fordító **adatfolyam-elemzéssel** követi, hogy egy változó értéke "lehet null" vagy "biztosan nem null" az adott ponton.

| Operátor | Jelentés | Példa és működés |
| --- | --- | --- |
| `T?` | a típus lehet null (jelölés) | `string? name` : a fordító figyelmeztet, ha ellenőrzés nélkül dereferálod |
| `?.` null-conditional | ha a bal oldal null, a teljes kifejezés null, **nem hívja meg** (rövidzár) | `user?.Address?.City` (típusa `string?`), `list?[0]`, `handler?.Invoke(x)` |
| `??` null-coalescing | a bal oldal, ha nem null, különben a jobb | `name ?? "ismeretlen"`, `x ?? throw new ArgumentNullException(nameof(x))` |
| `??=` | ha a változó null, ráadja az értéket | `_cache ??= new Dictionary<int, string>();` |
| `!` null-forgiving | "tudom, hogy nem null": **csak elnémítja a figyelmeztetést**, futásidőben nem csinál semmit | `var s = Find()!;` ha mégis null, később `NullReferenceException` lesz |
| `is null` / `is not null` | null-vizsgálat, **nem hívja** a felülírt `==` operátort | `if (obj is not null)` |

```csharp
string? input = GetInput();
int len = input.Length;            // figyelmeztetés: lehet null
if (input is not null) len = input.Length;     // OK: a fordító tudja, hogy itt nem null
int len2 = input?.Length ?? 0;     // null esetén 0

class Order { public string Name { get; set; } = null!; }   // EF/serializer tölti fel, a ! elnémítja a figyelmeztetést
class Dto { public required string Name { get; init; } }     // `required`: a létrehozónak kötelező megadni

bool TryGet(string key, [NotNullWhen(true)] out string? value) { ... }   // true esetén az out nem null
```

További attribútumok az elemzés pontosításához: `[NotNullWhen]`, `[MaybeNullWhen]`, `[NotNull]`, `[MemberNotNull]`. A futásidejű védelmet **külön kell megírni** (`ArgumentNullException.ThrowIfNull(x)`), az NRT nem kényszerít semmit futásidőben.

### 3.4 Egyenlőség: `==`, `Equals`, `GetHashCode`

- Referenciatípusnál az `==` és az alap `Equals` **referencia-egyenlőséget** vizsgál (kivéve ha felülírták). A `string` és a `record` értékalapon hasonlít.
- Ha felülírod az `Equals`-t, a **`GetHashCode`-ot is** (az egyenlő objektumoknak egyenlő hash kell). Különben `Dictionary`/`HashSet` hibásan működik. **Módosítható mezőre épülő hash** + kulcsként használat = az elem "elveszik" a gyűjteményben.
- A `struct` alapértelmezett `Equals`-a mezőnként hasonlít (reflection, lassú, boxing), ezért saját `IEquatable<T>`-t érdemes írni.

### 3.5 OOP: ami interjún előjön

- **Négy pillér:** egységbezárás (encapsulation), öröklés, polimorfizmus, absztrakció.
- **`virtual` / `override` / `new`:** a `virtual` metódus futásidőben a tényleges típus szerint hívódik (**dinamikus kötés**). A `new` elrejti az ős metódusát (**statikus kötés**, a deklarált típus dönt), ami félrevezető lehet.

```csharp
class A { public virtual string Who() => "A"; public string Hi() => "A.Hi"; }
class B : A { public override string Who() => "B"; public new string Hi() => "B.Hi"; }
A x = new B();
x.Who();  // "B"   (override: futásidejű típus)
x.Hi();   // "A.Hi" (new: a deklarált típus)
```

- **Abstract class vs interface:** az absztrakt osztály lehet állapotot (mezőt) és részleges implementációt tartalmaz, egy osztály csak egyet örökölhet. Az interfész szerződés, többet is implementálhat. A modern C# interfészben **default implementációt** is megenged. Szabály: viselkedési szerződésre interfész, közös kód + állapot esetén absztrakt osztály.
- **`sealed`:** nem örökölhető (kis teljesítménynyereség és tudatos tervezés).
- **Kompozíció az öröklés helyett:** az öröklés szoros csatolás, a kompozíció rugalmasabb.
- **`static`:** nem példányosítható osztály, statikus állapot = rejtett globális állapot, nehezen tesztelhető. A statikus konstruktor egyszer fut, szálbiztosan.
- **Hozzáférési szintek:** `public`, `internal` (assemblyn belül), `protected`, `private`, `protected internal`, `private protected`, `file`.
- **Extension method:** statikus metódus `this` paraméterrel, úgy hívható, mintha a típus tagja lenne (LINQ erre épül).
- **`partial`:** egy típus több fájlban (generált kód mellett).

#### Az OOP négy pillére részletesen

1. **Egységbezárás (encapsulation):** az adat és a rajta értelmezett viselkedés **egy egységben** van, a belső állapot el van rejtve, és csak ellenőrzött felületen keresztül érhető el. Cél: az **invariánsok védelme** (a szabályok mindig teljesüljenek) és a belső megvalósítás szabad változtathatósága.

```csharp
public class BankAccount
{
    private decimal _balance;                 // kívülről nem módosítható
    public decimal Balance => _balance;
    public void Withdraw(decimal amount)      // a szabály itt él, egyetlen helyen
    {
        if (amount <= 0 || amount > _balance) throw new InvalidOperationException();
        _balance -= amount;
    }
}
```

2. **Öröklés (inheritance):** egy osztály átveszi az ős tagjait (**"is-a"** viszony), és bővíti vagy felülírja. C#-ban egy osztálynak egyetlen őse lehet. Előny: újrahasznosítás, közös viselkedés. Kockázat: **szoros csatolás** és a törékeny alaposztály problémája (az ős változtatása elrontja az utódokat).
3. **Polimorfizmus (sokalakúság):** ugyanaz a hívás a tényleges típustól függően más viselkedést ad. **Futásidejű:** `virtual/override`, interfészek. **Fordítási idejű:** metódus túlterhelés (overload), generikusok.

```csharp
abstract class Shape { public abstract double Area(); }
class Circle(double r) : Shape { public override double Area() => Math.PI * r * r; }
class Rect(double w, double h) : Shape { public override double Area() => w * h; }

foreach (Shape s in shapes) Console.WriteLine(s.Area());   // mindegyik a saját Area-ját hívja
```

4. **Absztrakció:** a **lényeg kiemelése, a részletek elrejtése**. A hívó azt látja, *mit* tud az objektum (interfész, absztrakt osztály), azt nem, *hogyan*. Így `IEmailSender`-t használsz anélkül, hogy tudnád, SendGrid vagy SMTP van mögötte.

#### Hogyan működik a `virtual`?

Minden típushoz tartozik egy **method table**, a `virtual` metódusokhoz **slotokkal** (vtable). Minden objektum fejlécében van egy mutató a típusa method table-jére.

1. Híváskor a runtime az **objektum tényleges típusának** method table-jét nézi (nem a változó deklarált típusát).
2. A `virtual` metódus slotjából kiolvassa a cél metódus címét, és oda ugrik (**indirekt hívás**).
3. Az `override` az utódtípus tábláján **kicseréli a slot tartalmát**, ezért az ős típusú változón át is az utód kódja fut.

**Következmények:**

- A **nem virtuális** hívás célja fordításkor eldől, közvetlen és **inline-olható**, gyorsabb. A virtuális hívás kicsit drágább, és nehezebben optimalizálható (a JIT PGO-val sokszor **devirtualizálja**, ha mindig ugyanaz a típus).
- `sealed override` vagy `sealed class` segít a devirtualizálásban.
- `abstract` = virtuális, törzs nélkül, az utód köteles megvalósítani.
- A `new` modifikátorral elrejtett metódus **nem** virtuális: a deklarált típus dönt.
- **Csapda:** konstruktorból virtuális metódust hívni veszélyes, mert az utód mezői még nem inicializáltak (az ős konstruktora fut előbb).
- Az interfész-hívás hasonló, de külön "interface dispatch" mechanizmussal (gyorsítótárazott), kicsit drágább.

#### Mi a kompozíció és hogyan működik?

A **kompozíció** (**"has-a"**): az osztály **tartalmaz** más objektumokat (mezőben), és a feladatot **nekik delegálja**, ahelyett, hogy örökölné a viselkedésüket. A függőséget célszerűen **interfészként, konstruktoron át** kapja (dependency injection), így futásidőben és tesztben is cserélhető.

```csharp
// Öröklés: az OrderService "egy Logger" (rossz modell, szoros csatolás)
class OrderService : FileLogger { }

// Kompozíció: az OrderService "használ egy loggert"
class OrderService(ILogger logger, IPaymentGateway payments)
{
    public void Place(Order o)
    {
        logger.Log("Rendelés feldolgozása");
        payments.Charge(o);                  // delegálás a komponensnek
    }
}
```

|  | Öröklés | Kompozíció |
| --- | --- | --- |
| Viszony | is-a | has-a |
| Csatolás | szoros (az ős változása hat az utódra) | laza (interfészen át) |
| Cserélhetőség | fordításkor rögzített | futásidőben cserélhető (DI, Strategy, Decorator) |
| Tesztelés | nehezebb | könnyű (mock/fake) |
| Több "viselkedés" | csak egy ős | tetszőleges számú komponens |

**Mikor mégis öröklés:** valódi "is-a" viszony és teljesül az LSP, vagy a keretrendszer ezt kéri (`BackgroundService`, `ControllerBase`), illetve Template Method mintánál. **Szabály:** *kompozíciót az öröklés helyett*, ha kérdéses.

#### Hozzáférési szintek részletesen

| Módosító | Ki éri el? |
| --- | --- |
| `public` | bárki, bármely assemblyből |
| `internal` | csak ugyanabból az assemblyből (projektből) |
| `private` | csak a deklaráló típuson belül |
| `protected` | a deklaráló típus és az **utódai** (bármely assemblyben) |
| `protected internal` | **VAGY**: ugyanabból az assemblyből, **vagy** utódokból (más assemblyben is) |
| `private protected` | **ÉS**: csak a deklaráló típus utódai, **és** csak ugyanabban az assemblyben |
| `file` (C# 11) | csak az adott **forrásfájlban** (típusokra, generált kódhoz hasznos) |

**Alapértelmezések (ha nem írsz semmit):** a legfelső szintű típus `internal`, a típus tagja `private`, az interfész tagja `public`, az `enum` értékei `public`, a beágyazott típus `private`. **Tudnivalók:** a `protected` tagot az utód **csak a saját (vagy utód) típusú példányán** keresztül éri el. Teszteléshez az `[assembly: InternalsVisibleTo("MyApp.Tests")]` megnyitja az `internal` elemeket. A property accessorok külön szinten is korlátozhatók: `public int Id { get; private set; }`, vagy `{ get; init; }` (csak létrehozáskor írható). **Elv:** mindig a legszűkebb elérhetőséget add.

### 3.6 Modern C# funkciók (érdemes ismerni)

- **`record` / `record struct`:** értékalapú egyenlőség, `with` kifejezés (nem destruktív módosítás), tömör szintaxis: `public record Order(int Id, decimal Total);`. Immutabilis DTO-hoz és domain value object-hez kiváló.
- **`init` és `required`:** `init` csak létrehozáskor állítható, `required` kötelezően kitöltendő.
- **Primary constructor** (C# 12): `class Service(IRepo repo)`, a paraméter a típuson belül elérhető.
- **Pattern matching:** `is`, `switch` kifejezés, property/relational/list pattern.

```csharp
string Describe(object o) => o switch
{
    int n when n < 0      => "negatív szám",
    int                   => "szám",
    string { Length: 0 }  => "üres string",
    Order { Total: > 1000 } => "nagy rendelés",
    null                  => "null",
    _                     => "ismeretlen"
};
```

- **Tuple és deconstruction:** `(int Id, string Name) GetUser()`, `var (id, name) = GetUser();`.
- **Collection expressions** (`int[] a = [1, 2, 3];`), **raw string literal** (`"""..."""`), **global using**, **file-scoped namespace**, **top-level statements**, **local functions**, **`static abstract` interface members** (generic math), **`ref` fields**.
- **Lambda és closure:** a lambda elkapja a külső változót (referencia szerint, nem értékként!).

```csharp
var actions = new List<Action>();
for (int i = 0; i < 3; i++) actions.Add(() => Console.Write(i));
foreach (var a in actions) a();   // 333, mert mind ugyanazt az i-t látja
// A foreach ciklusváltozója iterációnként új, ott ez nem gond.
```

#### A modern C# funkciók magyarázata

**Collection expressions (C# 12): `int[] a = [1, 2, 3];`** Egységes szintaxis gyűjtemények létrehozására: ugyanazzal a `[...]` jelöléssel készíthetsz tömböt, `List<T>`-t, `Span<T>`-t, `ImmutableArray<T>`-t. A **céltípus** dönti el, mi jön létre (ezért `var a = [1,2];` nem fordul). A **spread** (`..`) elemeket fűz be: `int[] all = [..first, ..second, 99];`. Az üres gyűjtemény `[]`. A fordító optimalizál (pl. előre méretezés, `Span` esetén a stack használata).

```csharp
int[] a = [1, 2, 3];
List<string> names = ["Anna", "Béla"];
Span<int> s = [1, 2, 3];          // allokáció nélkül
int[] merged = [..a, 4, 5];       // [1,2,3,4,5]
```

**Raw string literal (C# 11): `"""..."""`** Többsoros string, amiben **nem kell escape-elni** semmit (idézőjel, backslash). A záró `"""` behúzása levágódik minden sorból, így a kód behúzása nem kerül a stringbe. Interpoláció: `$"""...{x}..."""` (ha a tartalomban `{}` van, `$$"""...{{x}}..."""`). Ideális JSON-hoz, SQL-hez, regex-hez.

```csharp
var json = """
    {
      "name": "Anna",
      "path": "C:\temp"
    }
    """;
```

**`global using` (C# 10):** egy fájlban kiadott `global using System.Text;` az **egész projektre** érvényes, nem kell fájlonként megismételni. Az SDK `ImplicitUsings` beállítása is így hozza az alap névtereket. Gyakori a `GlobalUsings.cs` fájl.

**File-scoped namespace (C# 10):** `namespace MyApp.Services;` egyetlen sor a fájl elején, nincs `{ }` blokk, így **eggyel kevesebb behúzási szint**. Fájlonként egy névtér lehet.

**Top-level statements (C# 9):** a `Program.cs`-ben közvetlenül írhatsz utasításokat, a fordító legenerálja a `Main` metódust és a `Program` osztályt. Az `args` elérhető, és a legfelső szinten `await` is használható. Projektenként **csak egy fájlban** lehet. Minimal API és kisebb eszközök alapja.

**Local function:** egy metódus **belsejében** deklarált metódus. Eléri a külső metódus lokális változóit (closure, de **nem allokál** delegate-et, mint a lambda), a `static` local function viszont nem fér hozzájuk, így biztosan nincs rejtett függés. Tipikus használat: rekurzió, és **argumentum-ellenőrzés iterátor előtt** (az iterátor lusta, a validáció viszont azonnal fusson).

```csharp
IEnumerable<int> Evens(int[] src)
{
    ArgumentNullException.ThrowIfNull(src);   // azonnal lefut a híváskor
    return Iterate();

    IEnumerable<int> Iterate()                // a lusta rész külön
    {
        foreach (var x in src) if (x % 2 == 0) yield return x;
    }
}
```

**`static abstract` interfésztagok (generic math, C# 11 / .NET 7):** az interfész **statikus tagot is előírhat** (operátor, `Parse`, `Zero`, factory), amit a típus megvalósít. Ezért írható **egyetlen generikus kód**, ami `int`-re, `double`-ra és `decimal`-ra is működik, **boxing és virtuális hívás nélkül**. A beépített `INumber<T>`, `IParsable<T>`, `IAdditionOperators<,,>` mind ilyen.

```csharp
public interface IShape<TSelf> where TSelf : IShape<TSelf>
{
    static abstract TSelf Create(double size);      // statikus követelmény
}

static T Sum<T>(IEnumerable<T> xs) where T : INumber<T>
{
    T acc = T.Zero;                  // statikus tag a típusparaméteren
    foreach (var x in xs) acc += x;  // operátor a típusparaméteren
    return acc;
}
Sum(new[] { 1, 2, 3 });        // int
Sum(new[] { 1.5, 2.5 });       // double
```

**`ref` mezők (C# 11):** egy `ref struct`-ban lehet **`ref` típusú mező**, ami egy másik változóra vagy memóriarészre mutat (nem másolatot tart). A `Span<T>` is így épül fel: egy `ref T` mező (az első elem) és egy hossz. Csak `ref struct`-ban megengedett (nem kerülhet heapre), és a `scoped` kulcsszóval együtt a fordító azt is ellenőrzi, hogy a referencia ne éljen túl azon, amire mutat.

```csharp
ref struct Window
{
    private ref int _first;     // ref mező
    private int _length;
    public Window(ref int first, int length) { _first = ref first; _length = length; }
}
```

### 3.7 Kivételkezelés

- `try / catch / finally`. A `finally` mindig lefut (kivéve folyamat-összeomlás). Szűrés: `catch (SqlException ex) when (ex.Number == 1205)`.
- **`throw;` vs `throw ex;`:** a `throw;` megőrzi az eredeti stack trace-t, a `throw ex;` felülírja. Mindig `throw;`.
- Ne nyeld le a kivételt (`catch { }`), ne használj kivételt normál vezérlésre (lassú). Ha az elvárt hiba (pl. validáció), adj vissza eredményt (`TryParse` minta, `Result<T>` típus).
- Saját kivétel: `Exception`-ből származtatva, jelentéssel bíró típusnévvel. Az `async` kivételek a `Task`-ba kerülnek, az `await` dobja újra. **`async void`** kivételei kezeletlenek maradnak és összeomlaszthatják a folyamatot, ezért csak eseménykezelőnél használható.
- ASP.NET Core-ban globális kezelés: `IExceptionHandler` / exception handling middleware, **ProblemDetails** (RFC 7807) válasz.

### 3.8 Gyűjtemények és belső működésük

| Típus | Jellemző | Mikor |
| --- | --- | --- |
| `List<T>` | dinamikus tömb, a kapacitás megduplázódik; index O(1), beszúrás/törlés közepén O(n) | alapértelmezett lista |
| `Dictionary<K,V>` | hash tábla, átlag O(1) keresés; a kulcsnak jó `GetHashCode` kell; nem szálbiztos | gyors kulcs szerinti elérés |
| `HashSet<T>` | egyedi elemek, O(1) tartalmazás | duplikátum szűrés, halmazműveletek |
| `Queue<T>` / `Stack<T>` | FIFO / LIFO | sorok, bejárások |
| `LinkedList<T>` | O(1) beszúrás ismert csomópontnál, rossz cache-lokalitás | ritkán |
| `SortedDictionary` / `SortedSet` | rendezett (fa), O(log n) | rendezett bejárás |
| `ConcurrentDictionary` stb. | szálbiztos | többszálú |
| `ImmutableList<T>`, `FrozenDictionary<,>` | változtathatatlan; a Frozen olvasásra optimalizált (.NET 8) | konfig, keresési táblák |

- Add meg a **kezdeti kapacitást**, ha ismered (`new List<int>(1000)`): kevesebb átméretezés és allokáció.
- **Interfészek hierarchiája:** `IEnumerable<T>` (csak bejárás) → `ICollection<T>` (Count, Add) → `IList<T>` (index). Paraméternek a legszűkebbet add (`IEnumerable<T>` vagy `IReadOnlyList<T>`), visszatérésnek a konkrétat.
- **Módosítás bejárás közben** `InvalidOperationException`-t dob ("Collection was modified").

#### Miért dob `InvalidOperationException`-t a gyűjtemény bejárás közbeni módosításkor?

A `List<T>` (és a legtöbb gyűjtemény) belül egy **`_version` számlálót** tart, amit **minden módosító művelet** (`Add`, `Remove`, `Insert`, `Clear`, `Sort`) növel. Az **enumerátor** a létrehozásakor elmenti a gyűjtemény akkori verzióját, és **minden `MoveNext()` híváskor összeveti** a jelenlegivel. Ha eltér, kivételt dob: *"Collection was modified; enumeration operation may not execute."*

**Miért tilos?** A módosítás közben az enumerátor belső állapota (aktuális index, belső tömb) **érvénytelenné válik**: elemeket kihagyna vagy kétszer dolgozna fel (törléskor az elemek eltolódnak), átméretezésnél a régi tömbön járna tovább. A csendben hibás eredmény helyett ez **fail-fast** viselkedés: azonnal és hangosan hibázik. A felismerés *best-effort* (a verziószámlálás nem szálbiztos), tehát többszálú módosításra nem védelem.

```csharp
foreach (var x in list)
    if (x < 0) list.Remove(x);        // InvalidOperationException a következő lépésnél
```

**Megoldások:**

```csharp
list.RemoveAll(x => x < 0);                       // 1) a legtisztább
foreach (var x in list.ToList()) list.Remove(x);  // 2) másolat bejárása
for (int i = list.Count - 1; i >= 0; i--)         // 3) visszafelé indexelve
    if (list[i] < 0) list.RemoveAt(i);
var toRemove = list.Where(x => x < 0).ToList();   // 4) előbb gyűjtsd, utána módosíts
```

További tudnivalók: a `Dictionary<,>` .NET Core 3.0 óta megengedi a `Remove` és `Clear` hívást bejárás közben (az `Add`-ot nem). A **szálbiztos gyűjtemények** (`ConcurrentDictionary`) bejárása nem dob kivételt, hanem *gyengén konzisztens* pillanatképet ad. Az **immutable** gyűjteményeknél a módosítás új példányt ad, a bejárt példány nem változik.

### 3.9 LINQ részletesebben

- Query szintaxis és method szintaxis (`Where`, `Select`, `GroupBy`, `Join`, `OrderBy`, `Any`, `First/Single/FirstOrDefault`, `Aggregate`, `Zip`, `Chunk`, `DistinctBy`, `MinBy`).
- **Streaming vs buffering:** `Where`, `Select` halasztott és streamelő. `OrderBy`, `GroupBy`, `Reverse` az egész forrást beolvassa, mielőtt az első elemet adná.
- `First()` kivételt dob, ha nincs elem, `FirstOrDefault()` alapértéket ad. `Single()` pontosan egyet vár. `Any()` olcsóbb, mint a `Count() > 0`.
- **`yield return`:** a fordító iterátor állapotgépet generál, lusta sorozatot ad. Hasznos nagy adatok streamelésére.

```csharp
IEnumerable<int> Evens(IEnumerable<int> src)
{
    foreach (var x in src)
        if (x % 2 == 0) yield return x;   // elemenként, memóriába töltés nélkül
}
```

- **`IAsyncEnumerable<T>` + `await foreach`:** aszinkron streamelés (adatbázis sorok, API lapozás).
- Forró úton a LINQ allokál (delegate, enumerator), ott sima ciklus gyorsabb. Ne optimalizálj idő előtt, mérj.

### 3.10 Delegate, event, lambda, expression tree

- **Delegate:** típusbiztos függvénymutató. Beépített: `Action<>`, `Func<>`, `Predicate<T>`. **Multicast:** több metódus is hozzáadható (`+=`).
- **Event:** a delegate védett burkolója. Konvenció: `EventHandler<TEventArgs>`, a hívás `handler?.Invoke(...)`. Memory leak veszély (leiratkozás).
- **Expression tree** (`Expression<Func<T,bool>>`): a lambda kódként, adatfaként. Az EF ebből fordít SQL-t, ezért `IQueryable` lambdájában csak az EF által lefordítható kifejezés használható.

### 3.11 Generikusok mélyebben

- A generikus típusokat a **CLR kezeli**, nem törlés (type erasure) mint Javában. Értéktípus-paraméterre a JIT külön natív kódot gyárt (nincs boxing), referenciatípusokra közös kódot használ.
- **Constraint-ek:** `where T : class`, `struct`, `new()`, `IComparable<T>`, `notnull`, `unmanaged`, alaposztály.
- `default(T)`, `typeof(T)`, **statikus mező generikus típusonként külön** (`Cache<int>` és `Cache<string>` más statikus állapotot kap).
- Variancia: `out`/`in`, lásd korábban.

### 3.12 Async/await részletesebben

- Az `async` metódus az első `await`-ig szinkron fut. Ha a várt `Task` már kész, nincs felfüggesztés.
- **`Task` vs `ValueTask`:** a `ValueTask` allokációt spórol, de szigorúbb használati szabályai vannak.
- **Fire-and-forget:** kezeletlen `Task` hibái elvesznek. Használj `BackgroundService`-t, queue-t, vagy legalább naplózó burkolót.
- **Ne használd az `async` kulcsszót, ha csak továbbadod a `Task`-ot** (`return _repo.GetAsync(id);`), kisebb overhead. Kivétel: `using` blokkon belül hívsz, vagy try/catch kell.
- `Task.Run` + `async` lambda, `Task.WhenAll` kivételkezelése (az első kivételt dobja az `await`, a többi az `AggregateException`-ben marad a `Task.Exception` alatt).
- **`SynchronizationContext`:** UI-nál/régi ASP.NET-nél vissza a megfelelő szálra, ASP.NET Core-ban nincs.

### 3.13 Reflection, attribútumok, source generator

Reflection lassabb és nem trimming/AOT-barát. Alternatíva: source generator (build-időben generál kódot), `Expression` tree-ből fordított delegate, cache-elt `MethodInfo`. Attribútumok: `[Obsolete]`, `[Serializable]`, `[JsonPropertyName]`, saját attribútum (`: Attribute`).

### 3.14 Szerializáció (System.Text.Json)

A `System.Text.Json` a gyors, beépített megoldás (a Newtonsoft.Json rugalmasabb, lassabb). Tudnivalók: camelCase konfiguráció, `JsonSerializerOptions` példány újrahasználata (cache), source generation (`JsonSerializerContext`) AOT-hoz és gyorsasághoz, `JsonConverter`, polimorfizmus (`[JsonDerivedType]`), enum string konverzió, `Stream`-alapú deszerializálás nagy adatnál.

### 3.15 Gyakori "csapda" kérdések

- **Miért `string` immutable, és mi az előnye?** Szálbiztos, cache-elhető hash, biztonságos kulcs, interning. Ára: minden módosítás allokáció.
- **`String` vs `string`:** alias, ugyanaz.
- **`IEnumerable` kétszeri bejárása** két lekérdezést/számítást jelent.
- **Closure + ciklusváltozó** (fent).
- **`DateTime` vs `DateTimeOffset`:** az utóbbi az UTC eltolást is tárolja, szerveroldalon UTC-t tárolj, `TimeProvider` (.NET 8) a tesztelhető idő.
- **Floating point összehasonlítás:** ne `==`, hanem tűréshatár.
- **`lock` objektum:** `private readonly object _lock = new();`, nem `this`, nem `typeof`, nem `string`.
- **Szálbiztos singleton:** `Lazy<T>` vagy statikus mező inicializáló, DI-ban `AddSingleton`.
- **`using` deklaráció:** `using var x = ...;` a hatókör végén disposeol.
- **Struct tömbben és `List<struct>`:** a `list[0].X = 5` fordítási hibát ad (másolatot módosítanál), tömbnél működik.
- **Integer overflow:** alapból ellenőrizetlen (körbefordul), `checked` blokkal kivételt dob.
- **`Equals` vs `ReferenceEquals` vs `==` stringnél**, lásd 3.4.

## 4. Tervezési minták a gyakorlatban

A tervezési minta egy visszatérő problémára adott, ismert szervezési megoldás, nem kötelező osztályszerkezet. A mintát a problémából érdemes felismerni: mit kell elkülöníteni, mi változik várhatóan, és milyen új bonyolultságot vállalunk? Az alábbi táblázat térkép; a működést és a döntési szempontokat utána találod.

| Minta | Egy mondatban | .NET-beli példa |
| --- | --- | --- |
| Factory | A létrehozás logikája egy helyen | `IHttpClientFactory`, `ILoggerFactory` |
| Builder | Összetett objektum lépésenként | `WebApplication.CreateBuilder`, `StringBuilder` |
| Singleton | Egy példány | DI `AddSingleton` (ne statikus) |
| Adapter | Illesztés egy várt interfészre | külső SDK mögé saját interfész |
| Decorator | Viselkedés hozzáadása wrapperrel | Scrutor `Decorate`, cache wrapper |
| Facade | Egyszerű belépési pont | alkalmazásszolgáltatás réteg |
| Proxy | Elérés vezérlése | EF lazy loading proxy, `DispatchProxy` |
| Strategy | Cserélhető algoritmus | `IComparer<T>`, fizetési szolgáltatók |
| Observer | Értesítés | `event`, `IObservable<T>`, domain event |
| Chain of Responsibility | Lánc, ami továbbadhat | ASP.NET Core middleware, `DelegatingHandler` |
| Template Method | Az ős adja a vázat | `BackgroundService.ExecuteAsync` |
| State | Viselkedés az állapottól függ | rendelés életciklus |
| Command / Mediator | Kérés mint objektum, közvetítő | MediatR, CQRS handlerek |
| Repository / UoW | Adatelérés absztrakció | `DbContext` maga is |
| Specification | Újrahasználható lekérdezési feltétel | Ardalis.Specification |
| Options | Típusos konfiguráció | `IOptions<T>`, `IOptionsSnapshot<T>`, `IOptionsMonitor<T>` |
| Outbox / Inbox | Megbízható üzenetküldés / deduplikáció | MassTransit, NServiceBus, saját megoldás |
| Saga | Elosztott folyamat kompenzációval | MassTransit state machine, Durable Functions |
| Circuit Breaker / Retry | Hibatűrés | Polly, `Microsoft.Extensions.Http.Resilience` |

**Gyors példa az IOptions családra (interjús kérdés):** `IOptions<T>` singletonként regisztrált, az értéke első használatkor jön létre és nem követi a változásokat. `IOptionsSnapshot<T>` scoped, scope-onként újraszámolódik; webalkalmazásban ez rendszerint kérésenként történik. `IOptionsMonitor<T>` singletonként változásértesítést is biztosít, ha az adott konfigurációs szolgáltató támogatja a változás jelzését.

**Mikor ne használj mintát:** ha nincs olyan változás vagy összetettség, amit kezelne. Egy rövid, stabil `switch` egyszerűbb lehet, mint külön osztályok és factory; a YAGNI azt jelenti, hogy nem építünk ki feltételezett jövőbeli igényekre infrastruktúrát.

### 4.1 Mit oldanak meg a minták?

**Létrehozás: Factory és Builder.** A factory elrejti, hogyan választunk ki és hozunk létre egy megvalósítást. Például egy értesítési csatorna alapján e-mail vagy SMS küldő készülhet. Előnye, hogy a hívó nem függ a konkrét típustól; hátránya, hogy az új implementáció kiválasztását valahol továbbra is kezelni kell. A builder más problémára válaszol: egy sok opcionális beállításból álló objektumot lépésenként, olvashatóan épít fel, majd `Build` hozza létre. Egy egyszerű konstruktor helyett nem feltétlenül érdemes külön buildert írni.

**Strategy, State és Template Method.** A Strategy ugyanarra a feladatra cserélhető algoritmusokat ad, például eltérő kedvezményszámításokat. A State is eltérő viselkedést választ, de az objektum *belső állapota* és az állapotátmenetek állnak a középpontban: egy lezárt rendelést például már nem lehet módosítani. A Template Method az öröklésre épít: egy alaposztály rögzíti egy folyamat vázát, a leszármazott bizonyos lépéseket felülír. Akkor hasznos, ha a lépések sorrendje közös, de az öröklési kötöttség miatt gyakran rugalmasabb a komponálás.

**Adapter, Decorator, Facade és Proxy.** Az adapter eltérő interfészeket illeszt: a külső levelező SDK fogalmait a saját `IEmailSender` szerződésre fordítja. A decorator ugyanazt az interfészt valósítja meg, mint a becsomagolt szolgáltatás, és viselkedést ad hozzá, például naplózást vagy cache-t. A facade több összetett művelethez ad egyszerűbb belépési pontot. A proxy elsősorban az elérést szabályozza, például késleltetett létrehozással; szerkezetük hasonló lehet, a szándék különbözteti meg őket.

**Observer és Chain of Responsibility.** Observer esetén a kibocsátó eseményt jelez, és több feliratkozó reagálhat rá. Egy C# `event` általában szinkron, azonos folyamaton belüli hívás: nem tartós üzenetsor, és egy kivétel befolyásolhatja a további feliratkozókat. A leiratkozás különösen fontos, ha a kibocsátó tovább él, mint a feliratkozó. A láncban minden elem feldolgozhatja a kérést, továbbadhatja vagy rövidre zárhatja: így működik az ASP.NET Core middleware is. A sorrend emiatt a viselkedés része.

**Command, Mediator és Specification.** A command egy szándékot és annak adatait csomagolja, például `CreateOrder`; a handler végzi el a munkát. A mediator a küldőt és a kezelőt választja szét, de önmagában nem jelent sem üzenetbrokert, sem aszinkron vagy elosztott végrehajtást. A specification egy üzleti szempontból elnevezett feltételt vagy lekérdezési szabályt fogalmaz meg. EF Core mellett a feltételnek a provider által lefordítható expression tree-nek kell maradnia, ha SQL-ben akarjuk kiértékelni.

**Repository, Unit of Work és Outbox.** A repository gyűjteményszerű hozzáférést kínál a tartósan tárolt objektumokhoz; a unit of work egy üzleti művelet változásait fogja össze. A `DbSet` és a `DbContext` már eleve ad ilyen szerepeket, ezért a pusztán minden EF-metódust továbbadó általános repository nem mindig hasznos. A domainre szabott absztrakció viszont indokolt lehet. Az outbox más problémát old meg: a helyi adatváltozás és a *publikálandó üzenet rekordja* kerül ugyanabba az adatbázis-tranzakcióba. A brokerbe küldés külön történik, ismétlődhet, ezért az üzenetfogyasztó legyen idempotens.

**Interjún:** egy minta nevén túl mondd el a problémát, a változás irányát és a költséget. Például: „A cache decoratorral a szolgáltatás szerződését megtartottuk, de kezelnünk kellett a lejáratot, az invalidálást és az egyidejű cache-feltöltéseket.”

### 4.2 Kódpéldák a legfontosabb mintákra

**Strategy** (cserélhető algoritmus, a `switch` helyett):

```csharp
public interface IDiscountStrategy { string Name { get; } decimal Apply(decimal price); }
public class BlackFriday : IDiscountStrategy { public string Name => "bf";      public decimal Apply(decimal p) => p * 0.7m; }
public class Loyalty     : IDiscountStrategy { public string Name => "loyalty"; public decimal Apply(decimal p) => p * 0.9m; }

public class PriceCalculator(IEnumerable<IDiscountStrategy> strategies)
{
    public decimal Calculate(string type, decimal price) =>
        strategies.First(s => s.Name == type).Apply(price);
}
// DI: services.AddTransient<IDiscountStrategy, BlackFriday>(); ... a .NET beinjektálja az összeset.
```

**Decorator** (naplózás a szolgáltatás köré, az eredeti kód érintetlen):

```csharp
public class LoggingProductService(IProductService inner, ILogger<LoggingProductService> logger)
    : IProductService
{
    public async Task<Product> GetAsync(int id)
    {
        logger.LogInformation("Loading product {ProductId}", id);
        return await inner.GetAsync(id);
    }
}
```

**Factory** (futásidőben dől el a típus):

```csharp
public INotifier Create(string channel) => channel switch
{
    "email" => new EmailNotifier(),
    "sms"   => new SmsNotifier(),
    _ => throw new ArgumentException(channel)
};
```

**Builder** (olvasható, lépésenkénti felépítés):

```csharp
var req = new RequestBuilder().Url("https://api/x").Header("Auth", token).Timeout(10).Build();
```

**Adapter** (külső SDK elrejtése a saját interfész mögé):

```csharp
public interface IEmailSender { Task SendAsync(string to, string body); }
public class EmailAdapter(ExternalMailClient client) : IEmailSender
{
    public async Task SendAsync(string to, string body)
    {
        var result = await client.SendAsync(to, body);
        if (!result.Success) throw new InvalidOperationException("Email delivery failed.");
    }
}
```

Az `ExternalMailClient` itt egy szemléltető, képzeletbeli SDK: a konkrét kliens eredményét és hibáit a saját szerződésre kell lefordítani.

**Observer** (esemény több feliratkozóval):

```csharp
public event Action<Order>? OrderPlaced;
OrderPlaced?.Invoke(order);     // a feliratkozókat a végén le kell iratkoztatni (-=)
```

**Command + Mediator** (kérés objektumként, közvetítőn át):

```csharp
public record CreateOrder(int CustomerId, List<Item> Items) : IRequest<int>;
var id = await mediator.Send(new CreateOrder(42, items));
```

**Specification** (újrahasználható lekérdezési feltétel):

```csharp
public static class OrderSpecs
{
    public static Expression<Func<Order, bool>> Overdue(DateTime now) =>
        o => o.DueDate < now && o.Status != OrderStatus.Paid;
}
var list = await db.Orders.Where(OrderSpecs.Overdue(now)).ToListAsync();
```

**Options** (típusos konfiguráció):

```csharp
builder.Services.Configure<SmtpOptions>(builder.Configuration.GetSection("Smtp"));
public class Mailer(IOptions<SmtpOptions> opts) { private readonly SmtpOptions _o = opts.Value; }
```

**Outbox** (DB-írás + üzenet atomi), a lényeg egy tranzakcióban:

```csharp
db.Orders.Add(order);
db.OutboxMessages.Add(new OutboxMessage(Guid.NewGuid(), "OrderPlaced", Json(order.Id)));
await db.SaveChangesAsync();    // egy tranzakció; külön worker küldi ki a brokernek
```

## 5. ASP.NET Core

### 5.1 Hogyan működik?

- **Kestrel:** a beépített, nagyon gyors, platformfüggetlen webszerver. Éles környezetben gyakran reverse proxy (IIS, Nginx, Azure Front Door/Application Gateway, ingress) mögött fut.
- **Pipeline:** a kérés a middleware láncon halad, a végén az endpoint (controller action, minimal API handler). Az `app.Use...` sorrend számít; a 5.9 pont végigvezet egy kérést.
- **Hosting modell:** Generic Host, `WebApplicationBuilder` (`builder.Services` = DI regisztráció, `app` = pipeline).
- **Request feldolgozás:** routing (endpoint routing) → model binding (route, query, body, header, form) → validáció → action → eredmény formázás (content negotiation, `IActionResult`/`TypedResults`).

### 5.2 Controller vs Minimal API

|  | Controllers | Minimal API |
| --- | --- | --- |
| Szerkezet | osztály + attribútumok, filterek, model binding konvenciók | lambda/handler, endpoint groups |
| Mikor | nagy, hagyományos API, sok filter, teljes MVC képesség | mikroszolgáltatás, kis API, gyors indulás |
| Teljesítmény | jó | bizonyos terheléseknél kisebb overhead; mérni kell |
| Szűrés | action filter | endpoint filter |

Mindkettő ugyanazt a pipeline-t és DI-t használja, kombinálhatók. `MapGroup` + `TypedResults` rendezetté teszi a Minimal API-t.

### 5.3 Dependency Injection mélyebben

- Beépített konténer, **konstruktor injektálás** az alap. Regisztráció: `AddSingleton/Scoped/Transient<TService, TImpl>()`.
- **Scoped** ASP.NET Core-ban a HTTP kérés. Háttérszolgáltatásban (`BackgroundService`) saját scope-ot kell nyitni (`IServiceScopeFactory`).
- **Captive dependency:** hosszabb életű szolgáltatás rövidebb élettartamúra függ. Fejlesztői módban a `ValidateScopes` jelzi.
- **Keyed services** (.NET 8): `AddKeyedSingleton<IFoo, A>("a")` + `[FromKeyedServices("a")]`, több implementációból választás.
- **Open generic** regisztráció: `AddScoped(typeof(IRepository<>), typeof(Repository<>))`.
- `IServiceProvider` közvetlen használata (**service locator**) antipattern, kerüld, kivéve factory/infrastruktúra kód.
- Kerüld a túl sok konstruktorparamétert (5+): jel, hogy az osztály túl sokat tud (SRP).
- Disposeolás: amit a konténer hoz létre, azt disposeolja. Amit `AddSingleton(instance)`-szel te adtál át, azt nem.

### 5.4 Konfiguráció és Options

Források: `appsettings*.json`, környezeti változók, user secrets, Azure Key Vault / App Configuration. **Options pattern:** `IOptions<T>` (első létrehozás után fix), `IOptionsSnapshot<T>` (scoped, scope-onként új érték), `IOptionsMonitor<T>` (változáskövetés, ha a provider jelzi). Validáció: `.AddOptions<T>().Bind(...).ValidateDataAnnotations().ValidateOnStart()` (rossz konfiguráció az indításkor derüljön ki, ne éles forgalomnál).

### 5.5 Authentication és authorization

- **JWT Bearer:** az API a tokent validálja (issuer, audience, lejárat, aláírás). **OpenID Connect** felhasználói bejelentkezésre, **OAuth 2.0** delegált hozzáférésre. Azure-ban **Microsoft Entra ID** (volt Azure AD) + `Microsoft.Identity.Web`.
- **Authorization:** `[Authorize]`, role, claim, **policy** (`AddAuthorizationBuilder().AddPolicy(...)`), **resource-based** (`IAuthorizationService.AuthorizeAsync(user, resource, requirement)`).
- **Managed Identity** és `DefaultAzureCredential`: jelszó nélküli hozzáférés Azure erőforrásokhoz (Key Vault, Storage, SQL).
- **Biztonság:** HTTPS/HSTS, CORS (csak szükséges origin), antiforgery (cookie alapú auth esetén), input validáció, paraméteres lekérdezések (SQL injection ellen), titkok nem kerülnek a kódba, rate limiting, túl sok adat ne szivárogjon a hibaválaszban.

### 5.6 Filterek, validáció, hibakezelés

- Az MVC filterei egymásba ágyazott pipeline-t alkotnak: authorization és resource filterek után történik a model binding, majd az action filter és az action; a result filter a válasz létrehozását veszi körül. Az exception filter meghatározott MVC-szakaszok kezeletlen hibáit kezeli, nem általános middleware-helyettesítő. Minimal API-ban `IEndpointFilter` használható.
- **Validáció:** DataAnnotations, FluentValidation, `[ApiController]` automatikus 400-as válasz érvénytelen modellre.
- **Hibakezelés:** `UseExceptionHandler` / `IExceptionHandler`, **ProblemDetails** formátum, ne szivárogtass stack trace-t élesben. Szándékos üzleti hibákra saját kivétel vagy `Result` típus.
- **Rövidre zárás:** `[ApiController]` + `ModelState`, `ActionResult<T>`, megfelelő HTTP státuszkódok (200, 201 + Location, 204, 400, 401, 403, 404, 409, 422, 429, 500, 503).

### 5.7 API tervezés (REST)

- Erőforrás-központú URL-ek (`/orders/{id}/items`), HTTP igék szemantikája (`GET` biztonságos és idempotens, `PUT` idempotens, `DELETE` idempotens, `POST` nem az).
- **Lapozás:** `offset/limit` egyszerű, de nagy offsetnél lassú. **Keyset (cursor)** lapozás nagy adatra stabil és gyors.
- **Verziózás** (`/v1/`, header, query), **idempotency key** a `POST`-hoz, **ETag/If-Match** a konkurens módosítás ellen, **szűrés/rendezés** szabványosan, **OpenAPI/Swagger** dokumentáció, **hosszú műveleteknél `202 Accepted`** + státusz végpont.
- **DTO-k** használata (ne add vissza közvetlenül az EF entitást): vezérelt szerződés, nincs túl-adás, nincs ciklikus referencia.

### 5.8 Teljesítmény és üzemeltetés

- **Output caching / response caching**, `IMemoryCache`, `IDistributedCache` (Redis), **HybridCache** (.NET 9, L1+L2 és stampede védelem).
- **`IHttpClientFactory`** (típusos kliensek, `DelegatingHandler`, Polly/Resilience), **kapcsolat-újrahasználat**, tömörítés (`UseResponseCompression`), **rate limiting** middleware (fixed window, sliding window, token bucket, concurrency).
- **Health checks** (`/health/live`, `/health/ready`), **OpenTelemetry** (traces, metrics, logs), **structured logging** (Serilog, `ILogger` message template-tel, ne string interpoláció), **Application Insights**, **correlation ID**.
- **Háttérfeldolgozás:** `BackgroundService`, `Channel<T>` queue, Hangfire/Quartz, Azure Functions, Service Bus workerek.
- **Valós idejű és más protokollok:** SignalR (WebSocket, több példánynál backplane), gRPC (HTTP/2, protobuf, belső szolgáltatás-hívás), Server-Sent Events.
- **Tesztelés:** unit teszt (xUnit/NUnit + Moq/NSubstitute), integrációs teszt `WebApplicationFactory<T>`, Testcontainers (valódi DB konténer), contract teszt. Az EF Core InMemory provider eltér a valóditól, inkább SQLite vagy Testcontainers.

### 5.9 A kérés útja egy konkrét példán

Egy `GET /orders/42` kérés először a szerverhez érkezik; a middleware-ek a regisztráció sorrendjében kapják meg, a válasz pedig visszafelé halad rajtuk. Egy middleware a következő elemet `await next(...)` hívással engedi futni, előtte és utána is végezhet munkát. Ha például már itt visszaad egy választ, az endpoint nem fut le. Ezért a kivételkezelő legyen a lefedni kívánt elemek előtt, a hitelesítés pedig előzze meg az engedélyezést.

Routing kiválasztja az endpointot, a keretrendszer a paramétereket a megfelelő forrásból köti, majd az endpoint meghívja az alkalmazáslogikát. A válasz készítése és szerializálása után a scope lezárul, és a konténer elengedi az általa létrehozott scoped függőségeket. MVC-ben az `[ApiController]` automatikus modellvalidációs 400-as válasza eltér a Minimal API szabályaitól; nem szabad mindkettőnél ugyanazt feltételezni.

**Élettartam és szálbiztonság:** singletonból alkalmazásonként egy példány van az adott konténerben, és párhuzamos kérések oszthatják meg, ezért a változtatható állapotát védeni kell. A scoped példány ugyanazon scope-on belül közös; webes kérésenként tipikusan új scope jön létre. A transient minden feloldáskor új példány, de ha egy singleton eltárolja, az a singletonnal együtt sokáig élhet. A `DbContext` scoped szokott lenni, és egyidejű műveletekre nem használható.

Háttérszolgáltatásban ezért nem a konstruktorba injektálunk scoped contextet: a singleton életű worker minden feldolgozási egységhez scope-ot nyit, abból kéri el a scoped szolgáltatást, majd lezárja a scope-ot. Így a context és az egyéb scoped erőforrások determinisztikusan felszabadulnak. A függőségek közvetlen konstruktorinjektálása marad az alap; a scope factory itt az életciklus kezelésére szolgál.

**Hitelesítés és jogosultság:** authentication megállapítja, hogy ki a hívó; authorization eldönti, elvégezheti-e a műveletet. Érvénytelen vagy hiányzó hitelesítés tipikusan 401, hitelesített, de jogosulatlan felhasználó esetén 403. Egy érvényes JWT önmagában nem igazolja, hogy a felhasználó hozzáfér egy konkrét rendeléshez: a tulajdonost vagy tenantot is ellenőrizni kell. A CORS böngészős hozzáférési szabály, nem helyettesíti a szerveroldali jogosultságkezelést.

**Külső HTTP-hívás:** a `HttpClient` használatakor az időtúllépést, a megszakítást és az átmeneti hibákat is tervezzük meg. Az `IHttpClientFactory` a handlerek élettartamát kezeli, csökkentve a kapcsolatkezelési hibák esélyét. Újrapróbálásnál gondold végig, hogy a távoli rendszer már végrehajtotta-e a műveletet: egy ismételt fizetési `POST` idempotenciakulcs nélkül duplikálhat.

**API-szerződés:** a 201-es válaszban célszerű az új erőforrás címét is megadni, 202 pedig azt jelenti, hogy a munkát elfogadtuk, nem azt, hogy sikeresen befejeződött. Az `ETag` és `If-Match` lehetővé teszi, hogy egy régi verzióra épülő módosítást visszautasítsunk. A Problem Details egységes hibaszerkezetet ad, de éles környezetben ne tartalmazzon belső kivételrészleteket.

## 6. Entity Framework Core és SQL

### 6.1 Mi az EF Core és hogyan működik?

Object-Relational Mapper (ORM): C# osztályok és adatbázis táblák közötti leképezés. A LINQ lekérdezést **expression tree**-ként elemzi, SQL-lé fordítja, a találatokat entitásokká materializálja. Fő elemek: `DbContext` (egy **unit of work** + repository), `DbSet<T>`, **change tracker**, **migrációk**, **provider** (SqlServer, Npgsql, SQLite).

- **DbContext életciklus:** rövid életű, **Scoped**, nem szálbiztos. Pooling: `AddDbContextPool` (allokáció spórolás). Soha ne oszd meg szálak között, párhuzamos feladatokhoz `IDbContextFactory<T>`.
- **Change tracking:** az entitás állapota (`Added`, `Modified`, `Deleted`, `Unchanged`, `Detached`). `SaveChanges` a változásokból generál `INSERT/UPDATE/DELETE`-et; ha a provider támogatja a tranzakciókat, egy hívás változásait alapértelmezésben atomi tranzakcióban menti. Snapshot alapú változásdetektálás (`DetectChanges`), ezért sok tracked entitás lassíthat.

### 6.2 Betöltési stratégiák

- **Eager loading:** `Include` / `ThenInclude` (JOIN).
- **Explicit loading:** `db.Entry(order).Collection(o => o.Items).LoadAsync()`.
- **Lazy loading:** proxy, első elérésnél lekérdez. **Csak óvatosan**, N+1 forrása, async-barát sem.
- **Projekció (`Select`) olvasásra:** csak a szükséges oszlopokat kérhetjük le; a tisztán skalár DTO-k nem követett entitások.
- **Split query:** több kollekciónál csökkentheti a JOIN-ok miatt megsokszorozódó eredményt, több lekérdezés árán. **Compiled query** (`EF.CompileAsyncQuery`) forró úton csökkentheti a lekérdezés-előkészítés overheadjét.
- **Filtered Include**, **global query filter** (soft delete, multi-tenancy: `HasQueryFilter(x => !x.IsDeleted)`, felülbírálható `IgnoreQueryFilters()`-szel).

### 6.3 Leképezés (modellezés)

- **Fluent API** (`OnModelCreating`/`IEntityTypeConfiguration<T>`) vs **attribútumok** (`[Key]`, `[MaxLength]`). A Fluent API a teljesebb.
- Kapcsolatok: egy-az-egyhez, egy-a-többhöz, több-a-többhöz (skip navigation), **owned types** (value object egy táblában), **value converter** (pl. enum → string, strongly-typed ID), **complex types**.
- **Öröklés:** **TPH** (egy tábla, discriminator, alapértelmezett, leggyorsabb), **TPT** (táblák típusonként, JOIN-ok), **TPC** (táblák konkrét típusonként, nincs JOIN).
- **Shadow property**, **computed column**, **sequence**, **default value**, **index** (`HasIndex(...).IsUnique().IncludeProperties(...)`), **temporal table** támogatás.
- **Konkurencia token:** `[Timestamp] byte[] RowVersion` vagy `IsConcurrencyToken()`.

### 6.4 Migrációk

`dotnet ef migrations add Name`, `dotnet ef database update`. Élesben **idempotens SQL script** (`dotnet ef migrations script --idempotent`) vagy **migration bundle** (`dotnet ef migrations bundle`), nem az alkalmazás indulásakor `Migrate()` több példánynál (versenyhelyzet). Destruktív változásokat (oszlop törlés) több lépésben, kompatibilisen (expand/contract) vezesd be, hogy a régi és új kód egyszerre működjön deploy közben.

### 6.5 Teljesítmény: a leggyakoribb hibák

- Tracking read-only esetben (→ `AsNoTracking`, vagy globálisan `UseQueryTrackingBehavior(NoTracking)`).
- **N+1** (→ `Include`/projekció/`AsSplitQuery`).
- `ToList()` túl korán, majd memóriában szűrés (→ szűrés `IQueryable`-n).
- Teljes entitás lekérése, amikor 2 oszlop kell (→ `Select`).
- Kliensoldali kiértékelés: az EF Core nem fordítható kifejezésnél hibát dob (régi verziókban csendben memóriában futott).
- `Contains` nagy listával (paraméterlimit), `Count()` helyett `Any()`.
- Egyenként `SaveChanges` ciklusban (→ batch, egy `SaveChanges`).
- Nem indexelt szűrő/rendező oszlop (→ execution plan, hiányzó index).
- **Raw SQL** és tárolt eljárás, ha az EF-fel nem hatékony: `FromSql($"...")` (paraméterezett, interpolációval is biztonságos!), `ExecuteSql`. **Soha ne fűzz össze stringet** felhasználói adatból (`FromSqlRaw` + konkatenáció = SQL injection).
- Dapper: gyors, kézi SQL, kiváló riportokhoz/olvasási oldalhoz (CQRS query oldal).
- Diagnosztika: `ToQueryString()`, `LogTo(...)`, `EnableSensitiveDataLogging()` csak fejlesztésben, interceptorok, MiniProfiler, Application Insights dependency tracking.

### 6.6 Tranzakciók és konkurencia (összefoglaló)

A tranzakciót támogató providernél egy `SaveChanges` hívás alapértelmezésben atomi. Explicit: `BeginTransactionAsync` (több `SaveChanges`, a savepoint támogatása és használata függ a providertől és konfigurációtól), `TransactionScope` (több kapcsolat/erőforrás, óvatosan, elosztott tranzakció eszkalálódhat). Retry esetén `CreateExecutionStrategy().ExecuteAsync(...)`. Optimista konkurencia (`RowVersion`, `DbUpdateConcurrencyException`: kliens nyer / adatbázis nyer / összevonás), pesszimista zárolás (SQL Serveren például `UPDLOCK`). **Izolációs szintek:** Read Uncommitted, Read Committed, Repeatable Read, Snapshot és Serializable; a pontos viselkedés és alapértelmezés adatbázisfüggő. SQL Serveren az **RCSI** verziózott olvasással csökkentheti az olvasók és írók blokkolását. Jelenségek: dirty read, non-repeatable read, phantom read, lost update.

### 6.7 SQL, amit tudni kell

- **JOIN-ok:** `INNER`, `LEFT`, `RIGHT`, `FULL`, `CROSS`, `APPLY`. `EXISTS` vs `IN`. `GROUP BY`/`HAVING`. **Window függvények** (`ROW_NUMBER()`, `RANK()`, `LAG/LEAD`, `SUM() OVER`). **CTE** (`WITH`), rekurzív CTE (hierarchia). `MERGE` (óvatosan), `OUTPUT`, `NOLOCK` kockázata (piszkos olvasás).
- **ACID:** Atomicity, Consistency, Isolation, Durability. **Normalizálás:** 1NF, 2NF, 3NF, BCNF. **Kulcsok:** PK, FK, természetes vs mesterséges, **GUID kulcs** (véletlen GUID klaszterezett kulcsként fragmentál, `NEWSEQUENTIALID()`/UUIDv7 jobb), `identity`.
- **Statisztikák, parameter sniffing** (a gyorsítótárazott terv az első paraméterre optimalizált, más értékre lassú lehet), **`OPTION (RECOMPILE)`**, **Query Store**, **deadlock gráf**.
- **Nézet, tárolt eljárás, függvény, trigger**: mikor melyik. Triggerek rejtett mellékhatások, kerüld, ha lehet.

### 6.8 Egy lekérdezés és egy módosítás útja

Az `IQueryable` nem kész adatlista, hanem a provider által értelmezhető lekérdezés leírása. A `Where` és `Select` jellemzően továbbépíti ezt; a `ToListAsync`, `SingleAsync` vagy az enumerálás indítja a lekérdezést. Például egy rendeléslista-oldalon először szűrünk, rendezünk és a kívánt mezőkre vetítünk, majd csak az eredményt kérjük le. A lekérdezés felső szintű projekciójában EF Core végezhet kliensoldali kiértékelést; egy nem lefordítható kifejezés másutt általában kivételt okoz. A pontos SQL-t és az execution plant ellenőrizni kell, nem elég a LINQ alakját nézni.

Tracking esetén a context az entitáshoz eredeti értékeket és állapotot tart fenn. Egy tulajdonság módosítása után a `SaveChangesAsync` felismeri a változást és kiadja az SQL-t. No-tracking olvasásnál ez a nyilvántartás elmarad, de nem következik belőle, hogy egy így kapott objektum módosítása automatikusan mentődik. A csak skalárértékekből álló DTO-projekció eleve nem követ entitásokat; ha a projekció entitást is tartalmaz, az követett lehet.

**N+1:** ha 100 rendelést lekérünk, majd mindegyikhez külön töltjük az elemeket, 101 lekérdezés is keletkezhet. A projekció vagy megfelelő `Include` összevonhatja a munkát. Több kollekció egyetlen JOIN-ja ugyanakkor megsokszorozhatja a sorokat; a split query csökkentheti ezt, több adatbázis-körút és esetleg eltérő időpontban látott adatok árán. A tényleges megoldást méréssel és szükséges konzisztenciával együtt válaszd ki.

**Index:** egy összetett `(CustomerId, CreatedAt)` index hasznos lehet a vevő szerinti szűréshez és idő szerinti rendezéshez, de a kulcsok sorrendje és az adatbázis optimalizálója számít. Az index gyorsíthat olvasást, viszont tárhelyet foglal és minden érintett írást drágít. Az execution plan mutatja meg, hogy a motor használja-e, és hol van scan, rendezés vagy drága lookup.

```sql
SELECT CustomerId, COUNT(*) AS OrderCount, SUM(Total) AS TotalAmount
FROM Orders
WHERE CreatedAt >= @fromDate
GROUP BY CustomerId
HAVING COUNT(*) >= @minimumOrders;
```

Itt a `WHERE` az összesítés *előtti* sorokat, a `HAVING` az összesítés *utáni* csoportokat szűri. A paramétereket az adatbázis-driver paraméterként adja át, nem szövegként fűzzük az SQL-hez. A `LEFT JOIN` akkor is megtartja a bal oldali sort, ha nincs jobb oldali párja; ha a jobb oldali tábla feltételét a `WHERE` részbe tesszük, a `NULL` sorokat könnyen kizárhatjuk, és a kívánt külső összekapcsolás jelentése megváltozik.

**Konkurencia és tranzakció:** ha két felhasználó ugyanazt a rekordot olvassa, majd menti, az utolsó felülírhatja a másikat. Konkurenciatoken esetén az EF az eredeti tokent is beépíti a módosítás feltételébe; ha közben megváltozott, `DbUpdateConcurrencyException` keletkezik. A kezelő újraolvashatja az adatot, felkérheti a felhasználót összevonásra vagy elutasíthatja a kérést. A `rowversion` SQL Server-specifikus megoldás; más providernél más tokenre lehet szükség. A tranzakció atomi végrehajtást ad, de az izolációs szinttől függ, milyen párhuzamos változásokat látnak a műveletek.

## 7. Munka nagy adatmennyiséggel

### 7.1 Alapelvek

Nagy adatnál három dolog dönt: **mennyit mozgatsz** (csak a szükséges adatot), **mennyit tartasz egyszerre a memóriában** (streaming, batch), és **mennyi munkát adsz a szerver helyett az adatbázisnak** (halmazalapú műveletek). A gondolkodásmód:

1. **Ne töltsd be az egészet.** `ToList()` egy milliós táblára OOM-hoz vagy GC-fagyáshoz vezet.
2. **Streamelj és batch-elj.** Dolgozz fel darabonként, folyamatos memóriahasználattal.
3. **Halmazalapú SQL > soronkénti C#.** Egy `UPDATE ... WHERE` nagyságrendekkel gyorsabb, mint 100 000 entitás betöltése és mentése.
4. **Mérj.** A szűk keresztmetszet lehet az IO, a hálózat, az index, a log, a lock, a GC vagy a CPU.
5. **Tervezz idempotens, újraindítható folyamatot.** Hosszú batch feladat félúton meg fog szakadni.

### 7.2 Nagy adat olvasása EF Core-ral

```csharp
// 1) Streaming: nem tölti be a teljes eredményt, soronként materializál
await foreach (var o in db.Orders.AsNoTracking()
                         .Where(o => o.Year == 2025)
                         .Select(o => new { o.Id, o.Total })   // projekció: csak ami kell
                         .AsAsyncEnumerable())
{
    Process(o);
}

// 2) Keyset (cursor) lapozás: stabil és gyors, nem lassul az oldalszámmal
int lastId = 0;
while (true)
{
    var page = await db.Orders.AsNoTracking()
        .Where(o => o.Id > lastId)
        .OrderBy(o => o.Id)          // indexelt, egyedi kulcs
        .Take(5000)
        .ToListAsync(ct);
    if (page.Count == 0) break;
    await ProcessBatchAsync(page, ct);
    lastId = page[^1].Id;
}
```

- **`Skip/Take` (offset) lapozás** nagy offsetnél lassú lehet (a kihagyott sorokat is fel kell dolgozni). **Keyset** lapozásnál a `WHERE Id > @last` megfelelő index mellett gyakran index-seekkel indulhat, így nem a korábbi oldalak számával nő a munka. Hátránya: nem lehet tetszőleges oldalra ugrani, a tényleges teljesítmény pedig a lekérdezéstől és az indextől függ.
- **Streaming közben** az adatbázis kapcsolat nyitva marad, ezért ne végezz benne lassú műveletet (pl. HTTP hívás soronként). Ilyenkor inkább batch-elj.
- **Projekció** (`Select`) és **`AsNoTracking`** a legfontosabb két trükk. Tracking + millió entitás = hatalmas change tracker.
- **Ha EF nem elég hatékony:** **Dapper** (`QueryUnbufferedAsync`) vagy ADO.NET `SqlDataReader` (`CommandBehavior.SequentialAccess`, nagy mezők streamelése).
- **Aggregáció az adatbázisban:** `GroupBy`, `SUM`, `COUNT` az SQL-ben, ne a memóriában. Riporthoz nézet, **indexed view** vagy előre számolt összesítő tábla.
- **`COUNT(*)` nagy táblán** drága lehet (teljes scan). Közelítő érték vagy karbantartott számláló tábla jöhet szóba.

### 7.3 Nagy adat írása, módosítása

```csharp
// Rossz: millió entitás betöltése és soronkénti módosítása
var all = await db.Orders.Where(o => o.Status == "Old").ToListAsync();
foreach (var o in all) o.Status = "Archived";
await db.SaveChangesAsync();

// Jó (EF Core 7+): egyetlen set-alapú UPDATE, nincs betöltés, nincs tracking
await db.Orders.Where(o => o.Status == "Old")
    .ExecuteUpdateAsync(s => s.SetProperty(o => o.Status, "Archived"));

await db.Orders.Where(o => o.CreatedAt < cutoff).ExecuteDeleteAsync();
```

**Tömeges beszúrás (bulk insert) lehetőségei:**

| Megoldás | Sebesség | Megjegyzés |
| --- | --- | --- |
| `AddRange` + egy `SaveChanges` | közepes | az EF batch-eli az INSERT-eket (SQL Serveren utasításcsoportokban), de a tracker memóriát eszik |
| **Chunkolt** `AddRange` + `SaveChanges` + `ChangeTracker.Clear()` | jó | 1000-5000-es adagokban, a tracker nem hízik |
| `AutoDetectChangesEnabled = false` | gyorsít | kevesebb `DetectChanges` hívás, tömeges műveletnél |
| **`SqlBulkCopy`** | nagyon gyors | SQL Server natív tömeges betöltés, minimális naplózással is (megfelelő feltételekkel), nem az EF-en keresztül megy |
| **Table-valued parameter / `OPENJSON`** | gyors | egyetlen hívással adag átadása tárolt eljárásnak |
| **Staging tábla + `MERGE`/`INSERT...SELECT`** | gyors, biztonságos | betöltés ideiglenes táblába, majd set-alapú upsert |
| Harmadik fél (EFCore.BulkExtensions, linq2db) | gyors | extra függőség, licenc ellenőrzendő |

```csharp
foreach (var chunk in items.Chunk(2000))
{
    db.Items.AddRange(chunk);
    await db.SaveChangesAsync(ct);
    db.ChangeTracker.Clear();      // a tracker ne nőjön a végtelenségig
}
```

**Fontos szempontok nagy írásnál:**

- **Tranzakciós napló (log) növekedés** és **lock escalation:** egy hatalmas tranzakció sokáig tart, sok zárat és sok logot foglal. Nagy törlést/módosítást **kisebb adagokban** végezz, például SQL Serveren `DELETE TOP (10000)` ciklussal. EF-ben a korlátozott törlés fordíthatósága providertől és verziótól függ; a generált SQL-t ellenőrizd.
- Az `ExecuteUpdate` és az `ExecuteDelete` azonnal végrehajtódik, és nem frissíti a change trackerben lévő példányokat. A több külön hívást csak explicit tranzakcióval tudod egy atomi egységbe fogni; az automatikus konkurenciatoken-ellenőrzést sem végzik el helyetted.
- **Indexek:** tömeges betöltésnél a sok index lassít. Néha érdemes betöltés előtt letiltani, utána újraépíteni (óvatosan, csak karbantartási ablakban).
- **Upsert (insert vagy update):** staging + `MERGE` vagy `INSERT ... WHERE NOT EXISTS` + `UPDATE ... JOIN`. Kerüld a "kérdezd meg, majd írd" mintát soronként.
- **Idempotencia és újraindíthatóság:** tárold a **checkpointot** (utoljára feldolgozott ID/időbélyeg, **watermark**), így a megszakadt feladat folytatható, a retry nem duplikál.
- **DbContext adagonként új** (vagy `Clear()`), ne éljen az egész futás alatt.

### 7.4 Nagy fájlok és streamek feldolgozása

- **Streamelj, ne olvasd be `byte[]`-be/`string`-be.** `StreamReader.ReadLineAsync`, `FileStream` nagy pufferrel (`useAsync: true`), `CopyToAsync`.
- **JSON:** `Utf8JsonReader` (alacsony szint) vagy `JsonSerializer.DeserializeAsyncEnumerable<T>(stream)` nagy tömbök elemenkénti feldolgozására. **CSV:** CsvHelper streamelve. **XML:** `XmlReader` (nem `XDocument`, ami az egész fát betölti).
- **`System.IO.Pipelines`** és **`ArrayPool<byte>`**: nagy áteresztőképességű, allokáció-szegény feldolgozás.
- **Memory-mapped file:** nagyon nagy fájl véletlen elérése.
- **Feltöltés/letöltés Azure Blob Storage-ba:** blokkos (block blob) feltöltés, **SAS URL-lel a kliens közvetlenül a tárhelyre tölt** (az API-t nem terheli), letöltésnél `Stream` visszaadása (`FileStreamResult`), `Range` kérések, **nem** szabad az egész fájlt memóriába tölteni az API-ban.
- **`MemoryStream`** nagy adatnál LOH-t terhel. Alternatíva: `RecyclableMemoryStream` (Microsoft.IO), vagy ideiglenes fájl.
- **Nagy válasz az API-ból:** `IAsyncEnumerable<T>` (a JSON elemenként folyik), tömörítés, vagy aszinkron export feladat: a kérés `202 Accepted`-et ad, a háttér egy fájlt generál a Blobba, a kliens linket kap.

### 7.5 Párhuzamosítás és backpressure

```csharp
// Korlátozott párhuzamosság: ne indítsd el 100 000 Task-ot egyszerre
await Parallel.ForEachAsync(ids,
    new ParallelOptions { MaxDegreeOfParallelism = 8, CancellationToken = ct },
    async (id, token) => await ProcessAsync(id, token));

// Producer/consumer korlátos Channel-lel: a termelő lelassul, ha a fogyasztó lemarad (backpressure)
var ch = Channel.CreateBounded<Item>(new BoundedChannelOptions(1000) { FullMode = BoundedChannelFullMode.Wait });
```

- A párhuzamosság felső korlátját az **adatbázis kapcsolat-pool, a külső API rate limit és a CPU** adja. Több szál nem mindig gyorsabb.
- **Backpressure:** korlátos sor/csatorna, hogy a gyors termelő ne tömje tele a memóriát.
- **TPL Dataflow** összetett pipeline-okhoz (`TransformBlock`, `ActionBlock`, korlátos kapacitással).
- **Egy `DbContext` szálanként/feladatonként**, sosem megosztva.

### 7.6 Adatbázis-oldali megoldások nagy táblákra

- **Indexelés és statisztikák:** lefedő, szűrt index, megfelelő oszlopsorrend. Gyakori ok: hiányzó index vagy elavult statisztika, parameter sniffing.
- **Particionálás (table partitioning):** a tábla logikailag több partícióra (pl. hónaponként) osztva. Gyors **archiválás** (partíció switch), karbantartás partíciónként, a lekérdezések **partition elimination**-nel csak a releváns részt olvassák.
- **Columnstore index:** analitikai/riport terheléshez, nagy tömörítés, gyors aggregáció. OLTP táblán óvatosan, vagy külön riport tábla.
- **Archiválás és adatmegőrzés:** a régi adat külön táblába/tárhelyre (cold storage). A "forró" tábla kicsi marad.
- **Read replica / olvasási skálázás:** riportok a másodlagos példányra (eventual consistency árán). Azure SQL **Hyperscale** és **read scale-out** erre való.
- **Sharding:** az adatot több adatbázisra osztod kulcs alapján (tenant, régió). Bonyolult (cross-shard lekérdezés, rebalansz), csak ha a vertikális skálázás és a particionálás kevés.
- **Denormalizálás, materializált nézet, indexed view, előre számolt aggregátum:** olvasási sebességért, írási bonyolultság árán. A **CQRS olvasási modell** ennek természetes helye.
- **Snapshot izoláció / RCSI:** az olvasók ne blokkolják az írókat nagy terhelésnél.
- **Temporal table, CDC (Change Data Capture), Change Tracking:** változáskövetés inkrementális feldolgozáshoz (nem kell mindig teljes tábla).
- **Soft delete + retention job:** a törölt rekordok rendszeres, adagolt végleges törlése.

### 7.7 Elosztott és adatplatform megoldások

| Probléma | Megoldás |
| --- | --- |
| Nagy mennyiségű feldolgozandó elem, egy példány kevés | **Queue + competing consumers** (Service Bus, RabbitMQ), a workerek számát a sor hossza szerint skálázod |
| Nagy munka felosztása és összegzése | **Fan-out / fan-in**, **Azure Durable Functions** |
| Folyamatos eseményfolyam, nagy áteresztés | **Azure Event Hubs / Kafka** (particionált log), stream feldolgozás |
| Analitika, riport, nagy aggregációk | külön **adattárház/lakehouse** (Synapse, Fabric, Databricks/Spark), nem az OLTP adatbázis |
| Adatok mozgatása rendszerek között | **ETL/ELT** (Azure Data Factory), **CDC** alapú replikáció |
| Hatalmas, séma nélküli, kulcs alapú elérés | **Cosmos DB** (jó **partíciókulcs** választása kritikus: egyenletes eloszlás, nincs forró partíció), Table Storage |
| Gyorsan változó, sokszor olvasott adat | **Redis** cache, **cache-aside** |
| Idősoros adat (telemetria) | idősoros adatbázis (Azure Data Explorer, TimescaleDB), partíció időszerint |
| Teljes szöveges keresés nagy adaton | Azure AI Search / Elasticsearch |

**OLTP vs OLAP:** az OLTP (tranzakciós) sok kicsi írás/olvasás, normalizált, az OLAP (analitikai) kevés nagy aggregáló lekérdezés, oszlopalapú, denormalizált. Ne futtass nehéz riportot az éles OLTP adatbázison.

### 7.8 Mikor melyik? Gyors döntési segéd

- **Kb. ezres-tízezres sor, normál API:** sima EF, `AsNoTracking`, projekció, lapozás.
- **Százezres-milliós sor, háttérfeldolgozás:** keyset lapozás vagy streaming, chunkolt feldolgozás, `ChangeTracker.Clear()`, szükség esetén Dapper.
- **Tömeges módosítás/törlés:** `ExecuteUpdate/ExecuteDelete`, adagolva, vagy tárolt eljárás.
- **Tömeges betöltés:** `SqlBulkCopy` / staging + `MERGE`.
- **Riport, aggregáció:** SQL oldali aggregáció, columnstore/előre számolt tábla, külön olvasási példány vagy adattárház.
- **Folyamatos, nagy volumenű adat:** queue/event stream, skálázható workerek, idempotens feldolgozás.
- **Nagy fájlok:** stream, Blob Storage, SAS közvetlen feltöltés, ne memóriában.

### 7.9 Interjús válaszvázlat

> *"Nagy adatnál először azt nézem, kell-e az egész adat a memóriába. Olvasásnál projekcióval, AsNoTracking-gel, keyset lapozással vagy streaminggel dolgozom, írásnál set-alapú műveleteket (ExecuteUpdate) vagy bulk betöltést (SqlBulkCopy, staging + MERGE) használok, adagolva, hogy a tranzakciós log és a lockok ne duzzadjanak. A feldolgozást idempotensre és újraindíthatóra tervezem checkpointtal. Ha egy példány kevés, queue + több worker, backpressure-rel. Riporthoz nem az éles OLTP adatbázist terhelem, hanem olvasási replikát vagy külön adattárházat használok. Mindig mérek, mielőtt optimalizálok."*

### 7.10 Példa: újraindítható export

Tegyük fel, hogy több millió rendelést kell exportálni. Először rögzítsük, milyen állapotot várunk: az export egy időpont konzisztens pillanatképe legyen, vagy elfogadható, hogy a feldolgozás alatt változó adatokat látunk? Az egyszerű keyset lapozás önmagában nem készít pillanatképet; az időközben változó sorok kimaradhatnak vagy ismétlődhetnek, ha a rendezési kulcsuk módosul.

Használjunk stabil, egyedi rendezési kulcsot, megfelelő indexet és csak a szükséges mezők projekcióját. Ha például dátum alapján rendezünk, a `(CreatedAt, Id)` pár biztosít egyedi sorrendet: a következő oldal feltétele nagyobb dátum, illetve azonos dátumnál nagyobb azonosító. A checkpointot csak a feldolgozás tartós befejezése után rögzítsük. Újraindításkor az utolsó adag még egyszer lefuthat, ezért a kimenet írása is legyen idempotens, vagy az adat és a checkpoint kerüljön közös tranzakcióba, ha ugyanabban a tárolóban vannak.

Streaming csökkentheti az egyszerre tárolt adatot, de hosszú ideig foglalhat kapcsolatot; az EF bizonyos retry- vagy split-query konfigurációk mellett belsőleg pufferelhet is. A batch méretét a memória, az adatbázis és az üzleti időkorlát alapján mérjük. A művelethez legyen megszakítás, naplózott előrehaladás és egyértelmű hibajelzés; részleges fájlt ne adjunk ki kész exportként.

## 8. Szoftverarchitektúra

### 8.1 Rétegek és stílusok

- **Réteges (N-tier) architektúra:** Presentation → Business → Data Access. Egyszerű, de a függőség lefelé mutat (az üzleti logika az adatelérésre épül), ami szorosan köti a technológiához.
- **Clean / Onion / Hexagonal (Ports & Adapters):** a **domain a közepén**, a függőségek befelé mutatnak. A "portok" a domain által definiált interfészek, az "adapterek" (EF, HTTP, queue) ezeket valósítják meg. Haszon: tesztelhetőség, cserélhető infrastruktúra.
- **Vertical Slice Architecture:** funkció (use case) szerint szervezett kód, nem réteg szerint. Egy slice-ban van minden (endpoint, handler, validáció, adatelérés). Kevesebb "mappa-ugrálás", jól illik a CQRS-hez.
- **Modular monolith:** egy deployolható egység, szigorú modulhatárokkal és publikus kontraktokkal, modulonként saját séma/táblák.
- **Mikroszervizek:** önállóan deployolható, saját adatbázisú szolgáltatások, ha a szervezet és a terhelés indokolja. Kellék: API gateway (YARP, APIM), service discovery, observability, CI/CD érettség.
- **Strangler Fig:** a legacy rendszer fokozatos kiváltása, a forgalom lépésenként az új komponensekre terelődik. **Anti-Corruption Layer (ACL):** a legacy/külső modell lefordítása a saját domainre, hogy ne szennyezze.

### 8.2 Domain-Driven Design (DDD) alapok

- **Ubiquitous language:** közös nyelv a fejlesztők és az üzlet között. **Bounded context:** egy modell érvényességi határa (a "Customer" mást jelent a számlázásban és a szállításban).
- **Entity** (azonosítóval, életciklussal), **Value Object** (érték alapú, immutable, pl. `Money`, `Address`, C# `record`), **Aggregate** (konzisztenciahatár, egy **aggregate root** a belépési pont, egy tranzakció egy aggregate-et módosít), **Repository** (aggregate-enként), **Domain Event** (valami történt, pl. `OrderPlaced`), **Domain Service**.
- **Anémiás domain modell** (csak getter/setter, a logika a service-ben) vs **gazdag domain modell** (a viselkedés az entitásban). Az utóbbi a DDD célja, de nem kötelező egyszerű CRUD-nál.

### 8.3 CQRS és Event Sourcing

- **CQRS:** külön írási (command) és olvasási (query) modell. Fokozatai: (1) csak külön osztályok, ugyanaz a DB, (2) külön olvasási modell/projekció, (3) külön adattár az olvasásra (eventual consistency).
- **Event Sourcing:** az állapot helyett az **események sorozatát** tárolod (append-only), az aktuális állapot az események visszajátszásából (vagy snapshotból) áll elő. Előny: teljes audit, időutazás, új projekciók. Hátrány: bonyolultság, eseménysémák verziózása, lekérdezéshez projekció kell. **Nem azonos a CQRS-sel**, de gyakran együtt használják.

### 8.4 SOLID és egyéb elvek

- **SOLID:** öt, egymással összefüggő objektumtervezési elv; részletek alább. **DRY** (ne ismételd magad, de a véletlen hasonlóságot ne olvaszd össze), **KISS**, **YAGNI**, **Law of Demeter** (kerüld a feleslegesen mély objektumláncokat), **Composition over inheritance**, **Separation of Concerns**, **Tell, don't ask**.
- **Kohézió és csatolás:** cél a magas kohézió (ami összetartozik, együtt van) és az alacsony csatolás.
- **12-factor app:** konfiguráció környezetből, stateless folyamatok, logok mint eseményfolyam, eldobható példányok, dev/prod paritás. A felhőnatív szolgáltatások alapja.
- **Technikai adósság:** tudatos, dokumentált kompromisszum (ADR: Architecture Decision Record, a döntés és indoka rögzítése).

**A SOLID elvek konkrétabban:**

- **SRP:** egy komponensnek egy jól körülhatárolt felelőssége, illetve változási oka legyen. A számla összegének számítása és a PDF-készítés különböző okból változhat.
- **OCP:** a stabil viselkedést lehetőleg bővítéssel, nem meglévő logika folyamatos átírásával változtassuk. Egy új kedvezményszabály strategyként hozzáadható, de csak akkor érdemes ilyen bővítési pontot építeni, ha valóban szükséges.
- **LSP:** egy leszármazott vagy implementáció helyettesíthető legyen az alaptípus szerződésének megtörése nélkül. Ha az interfész tetszőleges írást ígér, egy mindig kivételt dobó csak olvasható implementáció nem teljesíti a várakozást.
- **ISP:** a kliensek ne függjenek számukra szükségtelen műveletektől. Egy nagy adminisztrációs interfész helyett a csak olvasó ügyfél kaphat szűk olvasási szerződést.
- **DIP:** a magas szintű üzleti szabályok és az infrastruktúra egy megfelelő absztrakcióhoz igazodjanak; az üzleti kód ne a konkrét SQL- vagy HTTP-megvalósítás részleteitől függjön. A DI konténer eszköz a függőségek összerakására, nem maga az elv.

### 8.5 Hogyan választunk architektúrát?

Egy rendelés leadásánál a prezentáció fogadja a HTTP-kérést, az alkalmazási réteg vezényli a felhasználási esetet, a domain érvényesíti az üzleti szabályokat, az infrastruktúra pedig adatbázist és külső rendszereket ér el. Clean Architecture esetén a belső szabályok nem hivatkoznak közvetlenül például az EF Core-ra; a szükséges portot a belső oldal definiálja, az adapter valósítja meg. A függőség iránya és a futásidejű hívás iránya nem ugyanaz: egy belső szolgáltatás interfészen át hívhat külső adaptert.

A modular monolith akkor jó kiindulás, ha a csapatnak egyszerű telepítésre és helyi tranzakciókra van szüksége, de szeretné védeni a domainhatárokat. A mikroszerviz önálló telepítést és csapatonkénti autonómiát adhat, cserébe hálózati hibákat, adatszinkronizálást és több üzemeltetési feladatot hoz. A vertical slice elsősorban kódszervezés, ezért moduláris monoliton belül is alkalmazható.

**DDD példa:** a rendelés aggregate rootja nem engedi a fizetett rendelés önkényes módosítását. A `Money` value object összefogja az összeget és a pénznemet, így két külön pénznem összeadása nem marad észrevétlen. Az aggregate határait az invariánsok és a szükséges konzisztencia alapján kell megállapítani, nem minden kapcsolódó adatot kell egy nagy objektumgráfba gyűjteni. Más aggregate-ekkel gyakran azonosítókon és eseményeken keresztül kapcsolódunk.

**CQRS kontra event sourcing:** külön `PlaceOrder` és `GetOrder` kezelő már lehet CQRS ugyanazzal az adatbázissal, broker nélkül. Event sourcing esetén ezzel szemben a `Placed`, `Paid`, `Cancelled` események az elsődleges állapotforrások. Egy eseményséma hibája vagy változása a régi események feldolgozását is érinti; a projekciók késhetnek, ezért azonnali visszaolvasásnál ezt kezelni kell. Egyszerű CRUD esetén a többletköltség gyakran nem térül meg.

## 9. Elosztott rendszerek

### 9.1 Kommunikációs módok

| Mód | Mikor | Hátrány |
| --- | --- | --- |
| **REST/HTTP** | külső API, egyszerű kérés-válasz | szinkron, időzítési csatolás, kaszkádolt hibák |
| **gRPC** | belső, nagy teljesítményű szolgáltatások közötti hívás, streaming | böngészőből korlátozott, protobuf séma kell |
| **Üzenetküldés (queue)** | aszinkron, pufferelés, retry, laza csatolás | eventual consistency, nehezebb hibakeresés |
| **Eseményfolyam (log)** | nagy volumen, több fogyasztó, visszajátszás | partíciókezelés, sorrendiség csak partíción belül |

### 9.2 Message brokerek összehasonlítása

|  | **RabbitMQ** | **Azure Service Bus** | **Kafka / Event Hubs** |
| --- | --- | --- | --- |
| Modell | smart broker, exchange + queue | smart broker, queue + topic/subscription | elosztott, partícionált **log** |
| Erősség | rugalmas routing, egyszerű | menedzselt, session-ök, **dead-letter**, ütemezett üzenet, tranzakciók, duplikáció-szűrés | óriási áteresztés, visszajátszás, stream feldolgozás |
| Fogyasztás | az üzenet nyugtázás után törlődik | lock + complete, törlődik | az üzenet megmarad, a fogyasztó **offsetet** tárol |
| Sorrend | queue-n belül (versengő fogyasztónál sérülhet) | session-nel garantált | **partíción belül** |
| Mikor | feladat-sorok, routing | vállalati integráció Azure-ban | eseménynapló, telemetria, nagy adatfolyam |

**Kézbesítési garanciák:** *at-most-once* (elveszhet), **at-least-once** (duplikálódhat, a gyakorlati alap), *exactly-once* (csak szűk keretek közt, valójában *at-least-once + idempotens feldolgozás*). **Sorrendiség:** globálisan drága, partíció/session kulccsal (pl. egy rendelés összes eseménye ugyanazon a partíción).

### 9.3 Megbízható üzenetkezelés mintái

- **Outbox:** DB-írás és üzenet atomi, külön worker publikál (at-least-once).
- **Inbox / idempotens fogyasztó:** a feldolgozott `MessageId`-kat tárolod, a duplikátumot eldobod, vagy természetesen idempotens a művelet. A `UNIQUE` kulcs a legegyszerűbb védelem.
- **Dead-letter queue (DLQ):** a tartósan hibás (poison) üzenet külön sorba kerül, riasztás és kézi/automatizált újrafeldolgozás.
- **Retry + backoff + jitter**, **timeout** minden hálózati hívásra, **kompenzáció** hiba esetén.
- **Competing consumers:** több worker egy sorból, a terhelés megoszlik. **Prefetch** és **concurrency** hangolása.
- **Claim check:** nagy payload nem az üzenetben utazik, hanem Blobban, az üzenet csak a hivatkozást viszi.
- **Request-reply / correlation ID:** aszinkron válasz összekötése a kéréssel.

### 9.4 Konzisztencia és elosztott tranzakciók

- **CAP-tétel:** hálózati partíció (P) esetén **konzisztencia (C)** és **rendelkezésre állás (A)** között választasz. **PACELC:** partíció nélkül is van kompromisszum a **késleltetés (L)** és a konzisztencia (C) között.
- **Konzisztencia modellek:** erős (strong), **eventual**, **read-your-writes**, session, causal.
- **2PC** (kétfázisú commit): koordinátor, blokkolhat, ritkán praktikus mikroszerviz világban.
- **Saga:** lokális tranzakciók sorozata **kompenzáló lépésekkel**. *Choreography* (események, nincs központ, nehezen követhető) vs *orchestration* (központi vezérlő, jobban átlátható). Eszközök: MassTransit state machine, NServiceBus saga, **Durable Functions**.
- **Idempotencia:** a kulcs a megbízható elosztott rendszerekben. **Idempotency key** (kliens küldi), természetes idempotens műveletek (`SET`, nem `+=`).
- **Elosztott zár / leader election:** Redis alapú zár (RedLock vitatott, lejárat és *fencing token* kell), **Azure Blob lease**, adatbázis `sp_getapplock`. Ha csak lehet, kerüld a zárat, tervezz idempotens, particionált feldolgozást.

### 9.5 Hibatűrés (resilience)

- **Timeout:** minden külső hívásnak legyen. **Retry:** csak tranziens hibára és idempotens műveletre, exponenciális backoff + jitter.
- **Circuit Breaker:** Closed → Open (sok hiba után) → Half-Open (próbahívások). **Bulkhead:** erőforrások szeparálása (külön thread/kapcsolat-pool függőségenként), hogy az egyik hibája ne fogja el az egészet. **Fallback:** degradált válasz (cache, alapérték). **Rate limiting / throttling:** védelem és tisztességes elosztás.
- **Retry storm:** ha minden kliens egyszerre próbál újra, tovább terheli a bajban lévőt. Ellene: jitter, korlátos retry, circuit breaker, **retry budget**.
- **Graceful degradation:** a kritikus funkciók működnek akkor is, ha egy kevésbé fontos komponens leáll.
- **Chaos engineering:** szándékos hibainjektálás a rugalmasság teszteléséhez.
- .NET: **Polly v8** és `Microsoft.Extensions.Http.Resilience` (`AddStandardResilienceHandler()`).

### 9.6 Cache stratégiák

- **Cache-aside:** az alkalmazás tölti (olvasáskor nincs találat → forrás → cache). **Read-through / write-through / write-behind (write-back):** a cache réteg kezeli az olvasást/írást, a write-behind aszinkron ír, gyors, de adatvesztés-kockázat.
- **Invalidáció:** TTL, explicit törlés, esemény alapú. *"Csak két nehéz dolog van az informatikában: a cache invalidálás és az elnevezés."*
- **Cache stampede (thundering herd):** lejáratkor sok párhuzamos kérés a forrásra. Ellene: lock a feltöltésre, **jitteres TTL**, korai frissítés, **HybridCache**.
- **Cache penetration:** nem létező kulcsra folyton a DB-t éri. Ellene: negatív cache, Bloom filter.
- **Mit ne cache-elj:** nagyon gyorsan változó, felhasználóra szabott érzékeny adat megosztott cache-ben, olcsón újraszámolható adat.
- **Szintek:** böngésző/CDN → API gateway → alkalmazás (L1 memória) → elosztott (L2 Redis) → adatbázis.

### 9.7 Megfigyelhetőség (observability)

**Három pillér:** **logok** (strukturált, korrelációs azonosítóval), **metrikák** (kérésszám, késleltetés p50/p95/p99, hibaarány, telítettség), **trace-ek** (elosztott követés szolgáltatáshatáron át, **OpenTelemetry**, W3C `traceparent`). Mutatók: **RED** (Rate, Errors, Duration) szolgáltatásokra, **USE** (Utilization, Saturation, Errors) erőforrásokra, **SLI/SLO/SLA** és **error budget**. Riasztás tünetre (felhasználói hatás), nem minden belső mérőszámra.

### 9.8 Egy rendelés eseményének teljes útja

Rendelés leadásakor a szolgáltatás ugyanabban a helyi tranzakcióban menti a rendelést és az `OrderPlaced` outbox rekordot. Egy külön worker kiolvassa, elküldi a brokernek, majd elküldöttnek jelöli. Ha a küldés sikerül, de a worker még a jelölés előtt leáll, újrainduláskor ismét elküldheti ugyanazt. Ez nem rendellenesség: az outbox önmagában nem biztosít egyszeri kézbesítést.

A fogyasztó a stabil üzenetazonosítót és a saját adatváltoztatását ugyanabban a helyi tranzakcióban rögzíti; egy egyedi adatbázis-korlát megakadályozhatja a párhuzamos duplikátumok kétszeri feldolgozását. Csak sikeres commit után nyugtázza az üzenetet. Ha külső API-t is hív, arra a helyi tranzakció nem terjed ki: ott külön idempotenciakulcs vagy további outbox szükséges. A hibás üzenetekhez korlátozott retry, DLQ, riasztás és visszajátszási folyamat kell.

**Saga példa:** rendelés létrehozása → készletfoglalás → fizetés. Ha a fizetés végleg meghiúsul, a készletfoglalást kompenzáló művelet oldja fel, a rendelés pedig sikertelen állapotba kerül. A kompenzáció üzleti ellenművelet, nem időgép: egy már elküldött e-mailt nem lehet visszavonni. A lépések, időtúllépések és kompenzációk állapotát tartósan tárolni kell.

**Cache-aside példa:** olvasáskor cache-találat esetén a tárolt értéket adjuk vissza; különben az adatbázisból olvasunk, majd feltöltjük a cache-t. Írás után invalidálni lehet a kulcsot, de egy párhuzamos olvasás régi adatot tölthet vissza. TTL, verziózás vagy megfelelő szinkronizáció mérsékelheti a problémát; szigorú konzisztenciához más megközelítés kellhet. Felhasználófüggő eredménynél a kulcsnak a jogosultsági és tenantkontextust is tükröznie kell.

**Timeout, retry és breaker együtt:** a timeout korlátozza egy kísérlet várakozását, a retry átmeneti hibát próbál áthidalni, a circuit breaker pedig ideiglenesen leállítja a hívásokat, ha a függőség tartósan hibás. A teljes kérés időkeretébe az összes próbának és várakozásnak bele kell férnie. A nem biztonságosan ismételhető műveleteknél ne kapcsoljunk be automatikusan újrapróbálást.

## 10. System design: hogyan közelíts egy feladathoz?

### 10.1 Lépések interjún

1. **Követelmények tisztázása:** funkcionális (mit csináljon) és nem-funkcionális (terhelés, késleltetés, rendelkezésre állás, konzisztencia, adatmegőrzés, költség). Kérdezz!
2. **Becslés (back-of-the-envelope):** felhasználószám, kérés/másodperc, adatnövekedés, olvasás/írás arány.
3. **API és adatmodell** vázlata.
4. **Magas szintű architektúra:** kliens → load balancer → API → cache/DB/queue/blob.
5. **Mélyfúrás** a kritikus részekre (adatbázis, skálázás, hibakezelés).
6. **Szűk keresztmetszetek, hibaesetek, monitorozás.**
7. **Trade-offok kimondása** és hogy mit változtatnál, ha a követelmény módosul.

**Hasznos nagyságrendek:** 1 millió kérés/nap ≈ 12 kérés/s átlag (csúcs sokszorosa). Memóriaelérés \~100 ns, SSD \~100 µs, hálózati roundtrip egy régión belül \~0,5 ms, kontinensek között \~100+ ms. Az olvasás/írás arány dönti el a cache és a replica szükségességét.

### 10.2 Skálázás és rendelkezésre állás

- **Horizontális skálázás:** stateless szolgáltatás + load balancer, állapot külső tárban. **Vertikális:** erősebb gép, gyors, de plafonos.
- **Load balancing:** L4 vs L7, algoritmusok (round robin, least connections, hash), health check, TLS termination/re-encryption, sticky session kerülése, Azure: Load Balancer, Application Gateway, Front Door, Traffic Manager.
- **Magas rendelkezésre állás:** több példány, **availability zone**, több régió (active-active vagy active-passive), automatikus failover. **SLA számolás:** soros komponensek elérhetősége szorzódik (99,9% × 99,9% ≈ 99,8%).
- **Katasztrófa-helyreállítás (DR):** **RTO** (mennyi idő alatt állsz talpra) és **RPO** (mennyi adatot veszíthetsz). Backup, geo-replikáció, rendszeres helyreállítási teszt.
- **Adatbázis-skálázás:** index, cache, read replica, particionálás, sharding (shard kulcs választása: egyenletes eloszlás, kerüld a forró shardot), CQRS olvasási oldal.
- **Aszinkron feldolgozás:** a lassú munkát queue-ra teszed (`202 Accepted`), workerek skálázódnak a sor hossza szerint.
- **CDN:** statikus tartalom a felhasználóhoz közel.
- **Autoscaling:** metrika (CPU, kérésszám, queue hossz) alapján, min/max, cooldown, warm-up.

### 10.3 Minta feladat: dokumentum/videófeltöltő szolgáltatás

A kliens ne az API-n keresztül töltse fel a nagy fájlt: az API **rövid életű SAS URL-t** ad, a kliens **közvetlenül a Blob Storage-ba** tölt (blokkokban, megszakítás után folytatható). A feltöltés végén esemény (Event Grid/Service Bus) indít **utófeldolgozást** (vírusellenőrzés, metaadat, konverzió) **idempotens worker**ekkel, a státusz egy adatbázisban követhető, a kliens lekérdezi vagy értesítést kap. Fontos szempontok: méretlimit és tartalomellenőrzés, SAS jogosultság minimálisra szűkítve, retry és DLQ, tárolási szintek (hot/cool/archive) és adatmegőrzés, monitorozás. **Trade-off:** a közvetlen feltöltés tehermentesíti az API-t, de a validáció és a jogosultság kezelése összetettebb.

### 10.4 A feltöltő szolgáltatás részletes végigvezetése

**Követelmények:** például hitelesített felhasználók nagy fájlt töltenek fel, majd a feldolgozás állapotát látják. Tisztázandó a maximális méret, az egyidejű feltöltések száma, az adatmegőrzés és hogy mikor érhető el a fájl. A tárolási igény becslése: napi feltöltések × átlagos méret × megőrzési napok, plusz másolatok és feldolgozott változatok. Az átlagos forgalom mellett a csúcsot is külön kell becsülni.

**Folyamat:** az API jogosultságot ellenőriz, létrehoz egy feltöltési rekordot, és rövid életű, a konkrét blobhoz és szükséges művelethez kötött feltöltési jogosultságot ad. A kliens közvetlenül tölt a tárhelyre. Az esemény alapján egy worker ellenőrzi a fájlt és elvégzi a feldolgozást, majd tartósan módosítja a státuszt. A fájl csak a sikeres ellenőrzés után legyen elérhető; a kliens által megadott fájlnév vagy MIME-típus nem bizonyítja a tartalmat.

**Hibák:** esemény ismétlődhet vagy késhet, ezért a feldolgozás idempotens és újrapróbálható. Félbehagyott feltöltéshez lejárat és takarítás, tartós hibához DLQ és operátori eljárás kell. Több worker ne dolgozza fel ellenőrizetlenül ugyanazt a verziót; állapotátmenettel vagy megfelelő konkurenciavédelemmel koordinálhatók. A státuszlekérdezésnél is ellenőrizni kell, hogy a kérő jogosult-e az adott feltöltésre.

## 11. Azure, konténerek, CI/CD

### 11.1 Azure szolgáltatások, amiket ismerni kell

| Terület | Szolgáltatás | Egy mondatban |
| --- | --- | --- |
| Futtatás | **App Service**, **Container Apps**, **AKS**, **Azure Functions** | PaaS web/API, szerver nélküli kont. , Kubernetes, eseményvezérelt függvények |
| Adat | **Azure SQL**, **Cosmos DB**, **Storage (Blob/Queue/Table)**, **Redis Cache** | relációs, NoSQL, objektumtár, cache |
| Üzenet | **Service Bus**, **Event Hubs**, **Event Grid** | broker, eseményfolyam, esemény-útválasztás |
| Biztonság | **Key Vault**, **Managed Identity**, **Entra ID**, **Private Endpoint** | titkok, jelszó nélküli hozzáférés, identitás, privát hálózati elérés |
| Hálózat | **Front Door**, **Application Gateway**, **API Management**, **VNet** | globális/regionális L7, API kapu, hálózat |
| Megfigyelés | **Application Insights**, **Log Analytics**, **Azure Monitor** | telemetria, naplók, riasztás |

- **Managed Identity + `DefaultAzureCredential`:** nincs jelszó a konfigurációban, a szolgáltatás identitása kap jogosultságot (RBAC). Helyi fejlesztésnél a fejlesztő saját identitása.
- **Azure Functions:** triggerek (HTTP, Timer, Queue, Blob, Service Bus), hosting tervek (Consumption, Premium, Dedicated), **Durable Functions** hosszú, állapotos munkafolyamatra. Figyelj: cold start, időkorlát, idempotens kód (a trigger at-least-once).
- **AKS:** Deployment, Service, Ingress, **HPA** (Horizontal Pod Autoscaler), ConfigMap/Secret, liveness/readiness/startup probe, erőforrás request/limit (a .NET GC a konténer limitet tiszteletben tartja), rolling update.

### 11.2 Konténerek és Docker

Multi-stage Dockerfile (SDK image a buildhez, `aspnet` runtime image a futtatáshoz), nem root felhasználó, kis image (`-alpine`/`-chiseled`), `.dockerignore`, egy folyamat egy konténerben, konfiguráció környezeti változóból, a logok stdout-ra. Image-ek verziózása (ne `latest` élesben).

### 11.3 CI/CD és üzemeltetés

- **CI:** build, teszt, statikus elemzés, függőség- és sebezhetőségvizsgálat minden commitnál. **CD:** automatizált telepítés környezeteken át (dev → test → prod), jóváhagyási kapuk.
- **Telepítési stratégiák:** rolling, **blue-green** (két környezet, gyors visszaváltás), **canary** (kis forgalomrész az új verzióra), **feature flag** (a kód élesben van, a funkció kapcsolható). Adatbázis-változásnál **expand/contract**, visszafelé kompatibilis séma.
- **Infrastructure as Code:** Bicep, Terraform, ARM. Verziózott, ismételhető környezet.
- **Branching:** trunk-based vs GitFlow, rövid életű branchek, kód review, pull request.
- **Titokkezelés:** Key Vault, ne legyen titok a repóban, a pipeline is managed identity-t használjon.

### 11.4 Döntések és üzemeltetési következmények

App Service esetén a platform kezeli a webalkalmazás futtatási környezetének jelentős részét; Container Apps konténeres, eseményvezérelt skálázást is kínál. AKS nagyobb Kubernetes-szabadságot ad, de a klaszter, a hálózat és az üzemeltetés összetettsége is nagyobb. Functions eseményekre reagáló feladatoknál kényelmes, de a futásidő-korlátok és skálázási viselkedés a választott hosting tervtől függnek. A választást a terhelés, üzemeltetési képesség és költség indokolja, nem a technológia népszerűsége.

A konténer image a futtatáshoz szükséges fájlokat csomagolja; a konténer ennek futó példánya. A multi-stage buildben a fordítóeszközök a build image-ben maradnak, a végső image-be csak a publikált alkalmazás és a szükséges runtime kerül. A fájlrendszert ne tekintsük tartós tárolónak, a konfigurációt és titkokat ne égessük az image-be. A readiness azt jelzi, fogadhat-e forgalmat a példány; a liveness azt, hogy az alkalmazás újraindítást igényel-e. Egy átmenetileg elérhetetlen adatbázis miatti liveness-hiba újraindítási vihart okozhat.

A pipeline építsen és teszteljen reprodukálhatóan, majd ugyanazt a verziózott artifactot juttassa tovább a környezeteken. Canary esetén először kis forgalmat kap az új verzió, és a hibaarány, késleltetés vagy üzleti mutatók alapján döntünk a folytatásról. Visszaállításkor az adatbázisséma kompatibilitása is számít: először bővítünk, mindkét verziót támogató átmenetet biztosítunk, majd csak később távolítjuk el a régi oszlopot.

## 12. Tesztelés és kódminőség

- **Tesztpiramis:** sok gyors **unit teszt**, kevesebb **integrációs** (valódi DB Testcontainers-szel, `WebApplicationFactory`), kevés **end-to-end**. **Contract teszt** (Pact) a szolgáltatások között.
- **Unit teszt jó gyakorlata:** AAA (Arrange-Act-Assert), egy dolgot tesztel, determinisztikus (idő: `TimeProvider`, véletlen/IO injektálva), nem teszteli a keretrendszert, a mock csak a határokon (külső rendszer).
- **Mock vs Stub vs Fake:** a stub előre megadott választ ad, a mock a hívást is ellenőrzi, a fake egyszerűsített működő implementáció (pl. in-memory repository). **TDD**: piros → zöld → refaktor.
- **Kódminőség:** code review, statikus elemzés (Roslyn analyzerek, SonarQube), `.editorconfig`, nullable engedélyezve, kódlefedettség mint jelzés (nem cél), **mutation testing** (Stryker).
- **Teljesítményteszt:** load, stress, soak, spike. Eszközök: k6, JMeter, Azure Load Testing, BenchmarkDotNet (mikro szint).

### 12.1 Mit és milyen szinten teszteljünk?

Egy kedvezményszámítás üzleti szabályát gyors unit teszttel vizsgálhatjuk: ismert bemenetre a várt összeget ellenőrizzük, adatbázis és HTTP nélkül. Ha a szabály időtől függ, injektált `TimeProvider` mellett a teszt nem függ a gép órájától. A külső szolgáltatás stubja előre megadott választ ad; a mock akkor indokolt, ha maga az együttműködés, például egy üzenet elküldése is a követelmény része.

Integrációs tesztben az API-t és a valódi adatbázis-providert együtt vizsgáljuk: routing, validáció, DI, SQL-fordítás és tranzakció is részt vesz. A Testcontainers elkülönített adatbázis-példányt indíthat; az EF InMemory vagy SQLite nem bizonyítja a SQL Server-specifikus viselkedést. End-to-end teszt a teljes felhasználói folyamatot ellenőrzi, de lassabb és érzékenyebb a környezeti hibákra.

A lefedettség megmutatja, milyen kód futott, nem azt, hogy az ellenőrzések valóban jók-e. Egy konkurenciakezelési teszt például akkor értékes, ha két külön contexttel reprodukálja az ütközést és ellenőrzi a várható eredményt. Terhelésvizsgálatnál a valósághű adatmennyiség, a p95/p99 késleltetés, a hibaarány és az erőforrás-használat együtt értelmezendő; egy izolált mikrobenchmark nem helyettesíti az üzemi mérést.

## 13. Interjús stratégia és gyors összefoglaló

### 13.1 Hogyan válaszolj senior szinten?

1. **Kontextus:** mikor és miért ("Egy sok írásos, kis olvasású terhelésnél...").
2. **Működés:** röviden, pontosan, a mechanizmussal együtt.
3. **Alternatívák és trade-off:** mit nyersz, mit adsz fel.
4. **Saját példa:** valós projektből (probléma → döntés → alternatívák → eredmény).
5. **Korlátok:** mikor nem használnád, mi a kockázat.

**Hibák, amiket kerülj:** definíció bemagolása példa nélkül, "mindig X a jó" típusú állítás, mikroszerviz/CQRS/pattern erőltetése mindenre, a mérés kihagyása optimalizálás előtt, a hibaesetek és az üzemeltetés elfelejtése. **Ha nem tudod:** mondd el, hogyan járnál utána, és mit tudsz a szomszédos területről. Ez senior viselkedés.

**Gyakori viselkedési kérdések:** nehéz hiba, amit megoldottál; vitatott technikai döntés és hogyan győzted meg a csapatot; hogyan mentorálsz; hogyan becsülsz és kezeled a változó követelményt; mit tanultál egy hibás döntésből; hogyan működsz együtt frontendesekkel és PM-ekkel (API szerződés, mockolt kontraktus, OpenAPI).

**Kérdések, amiket te tehetsz fel:** hogyan néz ki a kódellenőrzés és a release folyamat, hogyan kezelik a technikai adósságot, mi a rendszer legnagyobb üzemeltetési fájdalma, hogyan mérik a minőséget.

### 13.2 Villámkártyák: ha ezt kérdezik, ezt mondd

| Kérdés | Rövid válasz |
| --- | --- |
| `async` új szálat indít? | Nem. Egy valóban aszinkron I/O várakozásakor nem kell külön szálat lefoglalni; a folytatás később ütemeződik. A `Task.Run` a thread poolra tesz munkát. |
| `ConfigureAwait(false)`? | Nem kéri a rögzített kontextusra vagy ütemezőre való visszatérést. Könyvtárkódban hasznos lehet; ASP.NET Core-ban általában nincs saját `SynchronizationContext`, de egyedi kontextus vagy ütemező esetén lehet hatása. |
| Stack vs heap? | Stack: lokális, gyors, frame-hez kötött. Heap: GC kezeli. Az értéktípus lehet heapen is (mező, boxing, closure). |
| Mi okoz memory leaket? | Elérhető marad: statikus gyűjtemény, event, closure, nem disposeolt erőforrás, captive dependency. |
| `struct` vs `class`? | `struct` kicsi, immutable érték, másolódik. `class` referencia, heap. |
| `IEnumerable` vs `IQueryable`? | Az `IEnumerable` enumerálható adatsor; az `IQueryable` provider által értelmezett kifejezést is hordoz. Korai `ToList()` a későbbi szűrés előtt letöltheti a szükségesnél több sort. |
| Scoped service singletonban? | Captive dependency, hiba. `IServiceScopeFactory`-val scope nyitás. |
| Middleware vs filter? | Middleware általános és korábbi, a filter az MVC pipeline-on belül lát action-kontextust. |
| N+1? | Lista + elemenként lekérdezés. `Include`, projekció, split query. |
| Tracking vs `AsNoTracking`? | Olvasásnál `AsNoTracking`, módosításnál tracking. |
| Covering index? | Non-clustered index `INCLUDE`-dal, ami minden szükséges oszlopot tartalmaz, nincs Key Lookup. |
| Nagy tábla módosítása? | `ExecuteUpdate`/`ExecuteDelete` adagolva, `SqlBulkCopy` betöltésre, ne tölts be entitásokat. |
| Nagy lista visszaadása API-ból? | Keyset lapozás, `IAsyncEnumerable`, vagy aszinkron export Blobba. |
| Outbox? | DB-írás + üzenet ugyanabban a tranzakcióban egy táblába, külön worker küldi ki. At-least-once, fogadónál idempotencia. |
| Duplikált üzenet? | Idempotens fogyasztó, `MessageId` dedup tábla, természetesen idempotens művelet. |
| Elosztott tranzakció? | Saga kompenzációval, outbox, eventual consistency. A 2PC ritkán praktikus. |
| Retry + circuit breaker? | Retry backoff+jitterrel idempotens műveletre. Breaker védi a bajban lévő függőséget. |
| Mikroszerviz vs modular monolith? | Mikroszerviz csak szervezeti/terhelési indokkal. Egyébként modular monolith. |
| Mikor ne pattern? | Ha nincs probléma, amit megoldana: YAGNI, rule of three. |
| Skálázás? | Stateless + load balancer + külső állapot, cache, queue, read replica. Először mérd a szűk keresztmetszetet. |
| TLS termination? | A load balancer fejti vissza a HTTPS-t. Érzékeny környezetben re-encryption kell. |

### 13.3 Ajánlott gyakorlás

- Minden fejezethez írj le egy **saját projektből vett példát** (probléma, döntés, alternatíva, eredmény).
- Írj kézzel egy kis **outbox + idempotens consumer**-t, egy **captive dependency** hibát és javítását, egy **N+1** javítását, egy **keyset lapozást** és egy **bulk betöltést**.
- Rajzold le fehér lapra a **feltöltő szolgáltatás** és egy **rendeléskezelő** rendszer architektúráját, és mondd el a trade-offokat hangosan.
- Olvasd át a használt technológiák friss dokumentációját (Microsoft Learn), mert a verziók és az alapértelmezett viselkedések változnak.

Egy gyakorlati kérdésre válaszolva ne csak a megoldás nevét mondd: „A rendelés és az esemény mentése külön lépés volt, ezért hiba esetén eltérhettek. Outboxot választottunk a helyi tranzakcióhoz, a fogyasztót pedig idempotenssé tettük, mert a publikálás ismétlődhet. Egyszerűbb alternatíva a közvetlen küldés, de ott kezelnünk kellene a részleges sikert.” Ez megmutatja a hibaforgatókönyvet, a döntést és a korlátot is. Saját eredményt vagy mérési számot csak akkor mondj, ha ténylegesen ismered.

## 14. WPF (Windows Presentation Foundation)

Ez a fejezet önálló: ha WPF-es cégnél lesz az interjú, itt van a működés, a kulcsfogalmak, a gyakori buktatók és az interjús kérdések. A végén külön lista foglalja össze, mi változott az elmúlt 6-7 évben.

### 14.1 Mi a WPF és hogyan épül fel?

A **WPF** egy **Windows-only** asztali UI keretrendszer. A .NET Framework 3.0 óta létezik, a **.NET Core 3.0** óta modern .NET-en is fut (nyílt forrású, `net8.0-windows` + `<UseWPF>true</UseWPF>`). Fő jellemzői:

- **Deklaratív UI XAML-lel:** a felület XML-szerű leírás, a logika C#-ban.
- **Vektoralapú, felbontásfüggetlen megjelenítés:** a mértékegység a **device-independent unit (DIU)**, 1 DIU = 1/96 hüvelyk, így a DPI-skálázás automatikus.
- **Retained mode renderelés:** nem te rajzolsz minden képkockát (mint a GDI+ alapú WinForms `OnPaint`-ben), hanem **vizuális objektumfát** építesz, amit a keretrendszer GPU-gyorsítással (DirectX-re épülő kompozíciós réteg) jelenít meg.
- **Erős adatkötés, stílusok, sablonok, animációk**, ami lehetővé teszi az MVVM mintát.
- **A vezérlők "lookless" felépítésűek:** a viselkedés és a megjelenés külön van (a megjelenést `ControlTemplate`-tel teljesen lecserélheted).

**Rétegek (nagy vonalakban):** `PresentationFramework` (vezérlők, layout, stílus, binding) → `PresentationCore` (UIElement, vizuális fa, input, média) → `WindowsBase` (DependencyObject, Dispatcher) → a nem managed kompozíciós motor (**milcore**) → DirectX.

|  | **WPF** | **WinForms** | **UWP / WinUI 3** | **MAUI / Avalonia** |
| --- | --- | --- | --- | --- |
| Renderelés | GPU, vektor, retained | GDI+, pixel, eseményre rajzol | GPU, modern | platformfüggő / saját |
| UI leírás | XAML | designer + kód | XAML | XAML |
| Platform | Windows | Windows | Windows (WinUI 3 modern Windows) | többplatformos |
| Erősség | érett, adatközpontú LOB alkalmazások, testreszabhatóság | egyszerű, gyors fejlesztés | modern kinézet, store | cross-platform |
| Mikor | nagy, hosszú életű vállalati asztali alkalmazás | kis belső eszköz | új Windows app | mobil + desktop, vagy nem Windows |

**XAML működése:** a szokásos buildelt WPF `.xaml` fájlból **BAML** (bináris XAML) készül, amely erőforrásként kerül az assemblybe. Az `InitializeComponent()` betölti, és példányosítja az objektumgráfot. Az `x:Name` általában mezőt generál a code-behind részleges osztályába, az `xmlns` névtereket köt, a `{...}` pedig markup extensiont jelöl. Az extension feloldásának pontos időzítése a konkrét típustól függ.

```xml
<Window x:Class="MyApp.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:vm="clr-namespace:MyApp.ViewModels"
        Title="Rendelések" Height="450" Width="800">
    <Window.DataContext><vm:OrdersViewModel/></Window.DataContext>
    <Grid Margin="12">
        <TextBlock Text="{Binding Title}" FontSize="20"/>
    </Grid>
</Window>
```

### 14.2 Alkalmazás életciklus

- **`App.xaml`/`App.xaml.cs`:** az `Application` objektum. Itt vannak a **globális erőforrások** (stílusok, témák), a `StartupUri` (az induló ablak) vagy a kézi indítás az `OnStartup`-ban.
- A `Main` generált, elindítja az `Application`-t és a **Dispatcher üzenetciklust** (`Application.Run`).
- **Leállítás:** `ShutdownMode` (`OnLastWindowClose`, `OnMainWindowClose`, `OnExplicitShutdown`).
- **Modern felépítés:** Generic Host + DI az `App.OnStartup`-ban; a lenti részlet csak az indítást szemlélteti:

```csharp
public partial class App : Application
{
    private IHost _host = null!;

    protected override async void OnStartup(StartupEventArgs e)
    {
        _host = Host.CreateDefaultBuilder()
            .ConfigureServices(s =>
            {
                s.AddSingleton<MainWindow>();
                s.AddSingleton<MainViewModel>();
                s.AddSingleton<IOrderService, OrderService>();
            }).Build();
        await _host.StartAsync();
        _host.Services.GetRequiredService<MainWindow>().Show();
        base.OnStartup(e);
    }

}
```

- A leállást külön meg kell tervezni: az `OnExit` nem várja meg egy `async void` felülírás folytatását, a Dispatcher már leállhat. Ha a host aszinkron leállítása szükséges, még az alkalmazás tényleges `Shutdown()` hívása előtt, vezérelt leállítási folyamatban várd meg, majd dispose-old a hostot. A hibákat és az esetleges időkorlátot is kezeld.
- **Globális hibakezelés (három szint):** `Application.DispatcherUnhandledException` (UI szál, itt lehet `e.Handled = true`), `AppDomain.CurrentDomain.UnhandledException` (nem kezelt, a folyamat leáll), `TaskScheduler.UnobservedTaskException` (el nem kapott Task hibák). Mindháromra naplózást tegyél.

### 14.3 Layout rendszer

A layout **két menetben** számolódik, minden elemre, a vizuális fa mentén:

1. **Measure:** a szülő megkérdezi a gyereket, mekkora helyre lenne szüksége az adott rendelkezésre álló méretből (`DesiredSize`).
2. **Arrange:** a szülő ténylegesen elhelyezi a gyereket egy téglalapba (`ActualWidth/Height`).

Ha egy tulajdonság megváltozik, ami a layoutot érinti, a rendszer érvényteleníti (`InvalidateMeasure/Arrange`), és az **újraszámolás a Dispatcher sorában, aszinkron** fut. Sok, mélyen egymásba ágyazott panel drága layoutot jelent.

| Panel | Működés | Mikor |
| --- | --- | --- |
| `Grid` | sorok/oszlopok: `Auto` (tartalom), `*` (arányos), fix pixel | általános felületek, a legrugalmasabb |
| `StackPanel` | egymás után, egy irányban, a gyereknek **végtelen** hely jut a fő irányban | kis listák, űrlap sorok (nagy listához nem, nem virtualizál) |
| `DockPanel` | élekhez dokkol, az utolsó kitölti a maradékot | menü/eszköztár/állapotsor |
| `WrapPanel` | sorokba tör | címke/gomb csoportok |
| `UniformGrid` | egyenlő méretű cellák | egyszerű rácsok |
| `Canvas` | abszolút pozíció (`Canvas.Left/Top`) | rajzolás, diagram |

```xml
<Grid>
    <Grid.ColumnDefinitions>
        <ColumnDefinition Width="Auto" SharedSizeGroup="Label"/>  <!-- a tartalom szélessége -->
        <ColumnDefinition Width="*"/>                             <!-- a maradék hely -->
        <ColumnDefinition Width="2*"/>                            <!-- kétszer annyi, mint az 1* -->
    </Grid.ColumnDefinitions>
    <Grid.RowDefinitions>
        <RowDefinition Height="Auto"/>
        <RowDefinition Height="*"/>
    </Grid.RowDefinitions>
    <TextBlock Grid.Row="0" Grid.Column="0" Text="Név:"/>
    <TextBox   Grid.Row="0" Grid.Column="1" Grid.ColumnSpan="2"/>
</Grid>
```

**Fontos fogalmak:** `Margin` (kívül), `Padding` (belül), `HorizontalAlignment/VerticalAlignment` (`Stretch` az alap), `MinWidth/MaxWidth`, `ScrollViewer` (a tartalomnak végtelen hely jut, ezért a virtualizáció elromolhat), `Visibility` (`Visible`, `Hidden` helyet foglal, `Collapsed` nem), `LayoutTransform` (layoutot érint) vs `RenderTransform` (csak megjelenítés, olcsóbb). **Tipikus hiba:** `Grid` helyett mélyen egymásba ágyazott `StackPanel`-ek.

### 14.4 Dependency Property (DP) és Attached Property

A **dependency property** a WPF tulajdonságrendszere. Nem sima CLR tulajdonság: az érték **nem az objektum mezőjében** van, hanem a **property rendszer** tárolja (`DependencyObject` ritka, szótár-szerű tárolója).

**Miért van rá szükség?**

- **Memória:** egy `Button`-nak száz tulajdonsága van, de a legtöbb az alapértéken áll. A DP csak a ténylegesen beállított értékeket tárolja (sparse storage).
- **Érték-feloldás:** több forrásból érkezhet érték (stílus, trigger, animáció, binding, öröklés), a rendszer sorrend szerint dönt.
- **Változásértesítés, validáció, kényszerítés (coerce)** beépítve.
- **Binding, animáció, stílus, tulajdonság-öröklés** csak DP-n működik. A binding **célja** mindig DP.

```csharp
public class Gauge : Control
{
    public static readonly DependencyProperty ValueProperty =
        DependencyProperty.Register(
            nameof(Value), typeof(double), typeof(Gauge),
            new FrameworkPropertyMetadata(0.0,
                FrameworkPropertyMetadataOptions.AffectsRender | FrameworkPropertyMetadataOptions.BindsTwoWayByDefault,
                OnValueChanged, CoerceValue),
            ValidateValue);

    public double Value                      // csak "csomagoló" a GetValue/SetValue körül
    {
        get => (double)GetValue(ValueProperty);
        set => SetValue(ValueProperty, value);
    }

    private static void OnValueChanged(DependencyObject d, DependencyPropertyChangedEventArgs e) { /* reakció */ }
    private static object CoerceValue(DependencyObject d, object v) => Math.Clamp((double)v, 0, 100);
    private static bool ValidateValue(object v) => !double.IsNaN((double)v);
}
```

**Érték-precedencia (egyszerűsítve, a legerősebbtől):** kényszerítés (coerce) → **aktív animáció** → **helyi érték** (`SetValue`, XAML attribútum, binding) → template trigger-ek → stílus trigger-ek → stílus setter-ek → téma stílus → **öröklés** (pl. `FontSize`, `DataContext`) → metaadat alapértéke. Ezért nem mindig érvényesül, amit beállítasz: a **helyi érték felülírja a stílust**, és egy animáció felülírja a helyit.

**Fontos:** a CLR wrapper-be **ne tegyél logikát** (a XAML és a binding a `SetValue`-t hívja, nem a wrapper-t). A reakciót a **PropertyChangedCallback** adja.

**Attached property:** egy másik típushoz "csatolt" DP, amit egy szülő definiál, a gyerek hordoz. Klasszikus a `Grid.Row`, `Canvas.Left`, `DockPanel.Dock`. Saját attached property-vel viselkedést adhatsz bármelyik elemhez (**attached behavior**):

```csharp
public static class FocusBehavior
{
    public static readonly DependencyProperty IsFocusedProperty =
        DependencyProperty.RegisterAttached("IsFocused", typeof(bool), typeof(FocusBehavior),
            new PropertyMetadata(false, (d, e) => { if ((bool)e.NewValue) ((UIElement)d).Focus(); }));
    public static void SetIsFocused(DependencyObject d, bool v) => d.SetValue(IsFocusedProperty, v);
    public static bool GetIsFocused(DependencyObject d) => (bool)d.GetValue(IsFocusedProperty);
}
// <TextBox local:FocusBehavior.IsFocused="{Binding SearchFocused}"/>
```

### 14.5 Adatkötés: forrás, cél és értesítés

A binding összeköti egy forrásobjektum tulajdonságát egy célobjektum dependency property-jével. A forrás általában a `DataContext`, amely a fán keresztül öröklődhet; így egy `Window` ViewModelje a belső vezérlők számára is elérhető. A `Path` megadja, melyik tulajdonságot olvassuk. A binding forrása sima CLR-tulajdonság is lehet; a cél általában dependency property.

```xml
<StackPanel>
    <TextBox Text="{Binding SearchText, Mode=TwoWay,
                            UpdateSourceTrigger=PropertyChanged}"/>
    <TextBlock Text="{Binding SearchText}"/>
</StackPanel>
```

Az első kötés a felhasználó gépelését a ViewModelbe is visszajuttatja, a második megjeleníti ugyanazt az értéket. `OneWay` csak forrásból célba, `TwoWay` mindkét irányba, `OneTime` egyszer, `OneWayToSource` pedig célból forrásba halad. Az alapértelmezett mód a cél dependency property metaadatától függ. A `TextBox.Text` forrásfrissítése alapértelmezésben fókuszvesztéskor történik; a fenti `PropertyChanged` minden módosításkor frissít, ami keresésnél kényelmes, de sok drága műveletet is indíthat.

Ahhoz, hogy a ViewModel változását a felület észrevegye, a forrás rendszerint `INotifyPropertyChanged`-et valósít meg. Gyűjteményelemek hozzáadásához és törléséhez `ObservableCollection<T>` ad értesítést, de az elemek saját tulajdonságváltozásához az elemtípusnak is értesítenie kell.

```csharp
public sealed class SearchViewModel : INotifyPropertyChanged
{
    private string _searchText = "";
    public event PropertyChangedEventHandler? PropertyChanged;

    public string SearchText
    {
        get => _searchText;
        set
        {
            if (_searchText == value) return;
            _searchText = value;
            PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(nameof(SearchText)));
        }
    }
}
```

Bindinghiba esetén először ellenőrizd a tényleges `DataContext`-et, a `Path` helyességét, a változásértesítést és a Visual Studio Output ablakának bindingüzeneteit. `RelativeSource`, `ElementName` vagy explicit `Source` segítségével a `DataContext` helyett más forrás is választható. A `Converter` megjelenítési átalakítást végezhet, de jelentős üzleti logika ne kerüljön bele.

### 14.6 MVVM és parancsok

Az **MVVM** a felület szervezési mintája: a Model az adatot és az üzleti szabályokat hordozza, a View a XAML és a hozzá tartozó megjelenítési viselkedés, a ViewModel pedig a View számára megfelelő állapotot és műveleteket tesz elérhetővé. A View bindingon keresztül figyeli a ViewModelt; így a megjelenítési döntések jelentős része ablak indítása nélkül tesztelhető. Nem tilos a code-behind: tisztán vizuális, a View-hoz kötött működés ott egyszerűbb lehet.

Az `ICommand` két lényeges művelete az `Execute` és a `CanExecute`; a `CanExecuteChanged` jelzi, hogy a futtathatóság újraértékelendő. Egy mentés gomb például csak érvényes, nem mentés alatt álló űrlapnál aktív. Az aszinkron parancsnál gondoskodni kell a kivételek kezeléséről, a megszakításról és arról, hogy egy dupla kattintás ne indítson véletlenül két mentést. Az `async void` kizárólag olyan eseménykezelőnél indokolt, amelynek aláírása ezt kívánja; a tényleges munkát `Task`-ot visszaadó metódus végezze.

Az űrlaphibák jelzésére használható `INotifyDataErrorInfo`, amely több és aszinkron validációs hibát is kezelhet. A UI-validáció javítja a használhatóságot, de az üzleti szabályt és szerveroldali ellenőrzést nem helyettesíti.

### 14.7 Események, erőforrások és sablonok

WPF-ben a **routed event** a fán is terjedhet. Bubbling esetén az esemény a forrástól felfelé halad, tunneling esetén a gyökértől lefelé, jellemzően `Preview` előtaggal; direct eseménynél nincs ilyen útvonal. A `Handled` beállítása befolyásolja, mely további kezelők kapják meg az eseményt. Ez segít például közös billentyűkezelésnél, de nehézzé teheti a hibakeresést.

Az erőforrásokat `ResourceDictionary` tartalmazza; az elem, a szülők, az alkalmazás és a téma erőforrásai között keresés történik. A `StaticResource` feloldása jellemzően betöltéskor történik, míg a `DynamicResource` hivatkozásként megmarad, így a későbbi erőforrásváltozásra is reagálhat. Dinamikus témaváltáshoz ezért utóbbi lehet megfelelő, állandó erőforráshoz az előbbi egyszerűbb.

A **Style** tulajdonságértékeket és triggereket fog össze, a **ControlTemplate** a vezérlő vizuális felépítését írja le, a **DataTemplate** pedig azt, hogyan jelenjen meg egy adatobjektum. Ha egy gomb ControlTemplate-jét lecseréled, a fókusz, a tiltott állapot és az akadálymentesség vizuális jelzéseire is figyelj. A logikai fa és a vizuális fa nem ugyanaz: egy sablon további vizuális elemeket hozhat létre, amelyek a logikai felépítésben nem ugyanúgy látszanak.

### 14.8 Dispatcher, teljesítmény és erőforrások

A WPF UI-elemei ahhoz a Dispatcher-szálhoz kötődnek, amely létrehozta őket. Hosszú számítás vagy blokkoló I/O ezen a szálon lefagyasztja a felületet. I/O-nál várjunk aszinkron módon; CPU-igényes, UI-hoz nem nyúló munkát szükség esetén háttérszálra lehet helyezni. A UI-t az UI Dispatcherre visszatérve, például `Dispatcher.InvokeAsync` segítségével módosítsuk. A `.Result` vagy `.Wait()` UI-szálon holtpontot is okozhat, ha a feladat folytatása ugyanarra a szálra vár.

Nagy listánál a **UI-virtualizáció** csak a látható elemekhez és környezetükhöz hoz létre vizuális konténereket; ez nem jelenti automatikusan, hogy az adatok is lapozva töltődnek be. A konténer-újrahasznosítás csökkenti a létrehozások számát. A nem megfelelő panel vagy egy külső `ScrollViewer` kikapcsolhatja a virtualizációt, ezért ellenőrizni és mérni kell. Az elemekben tárolt vizuális állapot újrahasznosításkor rossz elemre kerülhet, ha nem adathoz van kötve.

Memóriaszivárgást okozhat például egy hosszú életű szolgáltatás eseményére feliratkozó, de le nem iratkozó ViewModel. A vezérlő bezárásakor legyen világos, ki felel a feliratkozások és az `IDisposable` erőforrások elengedéséért; ahol megfelelő, a WPF weak event mintája is használható. A tényleges okot profilerrel és objektumreferencia-láncokkal vizsgáld.

### 14.9 Mi változott a modern WPF-ben?

- **.NET Core 3.0:** a WPF megjelent a modern, nyílt forrású .NET-vonalon. Továbbra is Windows-specifikus; a modern runtime nem teszi a WPF-et platformfüggetlenné.
- **.NET 8:** többek között mappaválasztó párbeszédablak és távoli asztali hardveres gyorsításhoz kapcsolódó fejlesztések érkeztek.
- **.NET 9:** Fluent téma, `ThemeMode` és a Windows kiemelőszínének támogatása bővítette a témázási lehetőségeket.
- **.NET 10:** további teljesítmény-, Fluent stílus- és vágólap-fejlesztések jelentek meg.

A részletek, követelmények és támogatási időszakok verziófüggők; lásd a Microsoft [WPF újdonságok](https://learn.microsoft.com/en-us/dotnet/desktop/wpf/whats-new/) oldalát. A régebbi .NET Framework-alkalmazás átállítása nem csak célkeretrendszer-csere: ellenőrizni kell a külső csomagokat, natív függőségeket és a futásidejű viselkedést.

### 14.10 Gyakori WPF-interjúkérdések

- **Miért nem frissül a kötött szöveg?** Ellenőrizd a `DataContext`-et, a tulajdonság nevét, a `PropertyChanged` eseményt és a bindinghiba-naplót.
- **Mi a különbség a `DataTemplate` és a `ControlTemplate` között?** Az előbbi az adat megjelenítését, az utóbbi a vezérlő vizuális szerkezetét írja le.
- **Miért fagy meg a felület?** A Dispatcher-szál blokkolódik; az I/O-t aszinkronul várjuk, a hosszú CPU-munkát szükség esetén háttérbe tesszük.
- **Miért lassú egy hosszú lista?** Lehet kikapcsolt virtualizáció, drága elemsablon vagy túl gyakori frissítés; mérés nélkül nem tudjuk, melyik.
- **Mitől tesztelhető az MVVM?** A megjelenítési állapot és a parancsok View nélkül is vizsgálhatók; a WPF-specifikus viselkedéshez viszont továbbra is szükség lehet integrációs vagy UI-tesztre.
