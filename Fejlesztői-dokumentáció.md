# Fejlesztői dokumentáció

## Verziózás

Az Emmet kételemű SemVer verziót használ `r` előtaggal (pl. `r1.0`), a következő konvenciókkal:

- Major verziót bumpolunk, ha valamilyen lényeges funkciót adtunk hozzá vagy látványosan fejlesztettünk.
- Minor verziót bumpolunk, ha csak kisebb hibajavítások, reszelések történtek.
- Minden változást a felhasználó szemszögéből nézünk. Pl. egy frameworkváltás észrevehető változások nélkül minor, attól függetlenül, hogy mennyi munkát igényelt.

Verzió publikálásakor:

- Add hozzá a verziót a `changelog.json` fájlhoz.
    - Ha a változások a felhasználó szemszögéből teljesen jelentéktelenek, akkor állítsd be rajta a `silent` property-t `true`-ra, mint pl. a 8.2-es release-nél. Ilyenkor az Emmet nem fogja külön értesíteni a felhasználókat (legalábbis akkor, ha a legutóbbi látogatásuk óta csak silent release-ek történtek).
- Publikálj egy release-t a GitHubon, és készíts hozzá egy új Git taget, egyező névvel.
    - A release leírásába a changelogban szereplő változáslistát szoktuk beletenni.
    - A publikálás után automatikusan elindul a deployment (lásd lentebb).

## Deployment

Az Emmet képes automatikusan frissíteni az éles webappot az emmet.emmanuelkozosseg.hu címen.

- Új release publikálásakor a GitHub Actions workflow automatikusan elindul és deploy-olja azt a commitot, amelyikre a release tagje mutat.
- A Deploy workflow kézzel is elindítható tetszőleges branch-re vagy tagre az Actions fülről.

### Saját fork deploymentje

A saját forkodat is tudod deploy-olni a saját szerveredre, ha létrehozod a következő változókat a repón:

- `FTP_HOST`: az FTP-szerver címe
- `FTP_USERNAME`
- `FTP_PASSWORD` (secretnek kell lennie, nem változónak)
- `FTP_SUBDIR`

A saját forkod esetében a kézi indítást érdemes használni.