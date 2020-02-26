
Mette a disposizione alcuni fonts in memoria, devono essere caricati nelle risorse (Resources) del progetto 

<br>

**cTrader_GURU.Font.FontFamily.GetFontFamily** ( FontFamilyType myFFtype )

<br>

|Tipo|Parametro|Descrizione|Default|
|--|--|--|--|
| *FontFamilyType*|**myFFtype**|il carattere enum da utilizzare|*

<br>

```
private void Form1_Load(object sender, EventArgs e){

         cTrader_GURU.Font.FontFamily myFF = new cTrader_GURU.Font.FontFamily();
         System.Drawing.FontFamily ffCenturyGothic = myFF.GetFontFamily(cTrader_GURU.Font.FontFamilyType.CenturyGothic);

         foreach (Control c in this.Controls ) {

             if (c == null) continue;

             string currentFontName = c.Font.FontFamily.Name.ToUpper();

             if(currentFontName.Equals("MICROSOFT SANS SERIF") ) c.Font = new Font(ffCenturyGothic, c.Font.Size, c.Font.Style);

         }
         
}
```
<br>

Nell'esempio precedente quando si carica il form vengono cambiati tutti i fontfamily dei controlli con un font standard, è solo un esempio per rendere l'idea.
