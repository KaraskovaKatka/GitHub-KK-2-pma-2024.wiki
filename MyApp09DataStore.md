# SHAREDPŘEFERENCES
- Ukládání jednoduchých textových hodnot (např. uživatelské jméno, nastavení zvuku, téma aplikace)
- Aplikace, kde na výkonu a odolnosti dat nezáleží tolik
1. Malé aplikace - když aplikace vyžaduje jen minimální ukládání dat (např. uživatelské nastavení)
2. Jednoduchost - pokud je důležité, aby implementace byla rychlá a snadná
3. Starší zařízení - když potřebujete podporu i pro starší Android verze (API < 21)
# DATASTORE 
- Ukládání reaktivních nastavení (např. téma aplikace, jazyk)
- Aplikace s větším objemem konfigurací (např. více uživatelských profilů)
- Sledování změn dat v reálném čase (např. změny nastavení synchronizované mezi zařízeními)
1. Moderní aplikace - když pracujete s moderními technologiemi Androidu (korutiny, Flow)
2. Bezpečnost dat - když potřebujete zajistit vyšší odolnost proti poškození dat (např. při pádu aplikace)
3. Reaktivní přístup - když potřebujete sledovat změny dat v reálném čase
4. Větší množství dat - když ukládáte více hodnot nebo komplexní typy dat