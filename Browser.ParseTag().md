Pensata per effettuare una ricerca in un codice html ma in realtà si può applicare in qualsiasi scenario, tutto dipende dal pattern di ricerca.

<br>

**cTrader_GURU.Web.Browser.ParseTag** (string html, string regexTag)

<br>

|Tipo|Parametro|Descrizione|Default|
|--|--|--|--|
| *string*|**html**|codice html dove effettuare la ricerca|*
| *string*|**regexTag**|il pattern di ricerca|*

<br>

```
using System;
using cAlgo.API;
using cTrader_GURU.Web;
using System.Text.RegularExpressions;

namespace cAlgo.Robots
{
    [Robot(TimeZone = TimeZones.UTC, AccessRights = AccessRights.None)]
    public class TestDLL : Robot
    {

        protected override void OnStart()
        {

            MatchCollection mylinks = Browser.ParseTag("html source code", "href=['\"]([^'\"]+?)['\"]");

            if (mylinks.Count > 0)
            {
        
               foreach (Match mylink in mylinks)
               {
             
                  string myhref = mylink.Groups[1].Value;
        
               }
             
            }

            Stop();

        }

    }

}
```
<br>

Potrebbe sembrare inutile ma è sempre meglio fissare un metodo per fare questo genere di operazioni.