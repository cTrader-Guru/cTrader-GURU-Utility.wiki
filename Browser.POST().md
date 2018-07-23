
Richiesta POST per pagine web, restituisce il source e tiene conto dei redirect e del protocollo di sicurezza.

<br>

**cTrader_GURU.Web.Browser.POST** (string url, NameValueCollection data, bool nocache = false, string useragent = "cTrader GURU")

<br>

|Tipo|Parametro|Descrizione|Default|
|--|--|--|--|
| *string*|**url**|la pagina da richiedere|*
| *NameValueCollection*|**data**|parametri POST|*
| *bool*|**nocache**|richiede ogni volta una pagina nuova|# false
| *string*|**useragent**|user-agent personalizzato|# cTrader GURU

<br>

```
using System;
using cAlgo.API;
using cTrader_GURU.Web;

namespace cAlgo.Robots
{
    [Robot(TimeZone = TimeZones.UTC, AccessRights = AccessRights.None)]
    public class TestDLL : Robot
    {

        protected override void OnStart()
        {
        
            var data = new NameValueCollection();
            data["username"] = "gUrU";
            
            string homepage = Browser.POST( "https://ctrader.guru/", data );

            Print( "Source --> {0}", homepage );

            Stop();

        }

    }

}
```
<br>

Molto utili per leggere informazioni inerenti le news o altri dati finanziari.
