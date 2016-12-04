Připrav mi jakýsik template GAE projektu:

Využívá https://github.com/fnx-io/ofy-tools a má v sobě správu uživatelů:

- guice
- web module
- service module
- api module
- endpoint na správu userů
- Ng2.Dart admin
- práva, hydratace
- v podstatě průřez komplet vrstvama, tak jak je máme v CD

User je email, heslo a role. Role je pole enumu, zatim pouze SUPERUSER nebo null. SUPERUSER může volat enpoint na administraci userů. UI je ovšem připraveno na to, že těch rolí je víc a různý.

Zbytek domluvíme. Package:

io.fnx.backend

Představuju si to tak, že to bohapustě naklonuju, změnim "backend" package na něco jinýho a doplňuju další featury podle potřeby.

