Please be aware that **this code requires the Firestorm Viewer**!

1. Download the [XOBJ](https://github.com/JasXSL/SL-XOBJ) and the [GoThongs](https://github.com/JasXSL/GoThongs) libraries.
2. Create a folder like C:\SL_Libraries
3. Unzip the files in there so you have the following folders:
  * C:\SL_Libraries\xobj_core
  * C:\SL_Libraries\xobj_toonie
  * C:\SL_Libraries\got
4. Load up firestorm and open a script window.
5. Click the cogs icon at the top of the script editor to open up Editor Preferences.
6. Check "Enable LSL preprocessor", "Script Optimizer", and "#includes from local disk"
7. Set the preprocessor include path to C:\SL_Libraries
8. Close and re-open the script editor.
9. Test the following code to see if it worked:

<pre>
#include "got/_core.lsl"
default
{
    state_entry()
    {
        Alert$freetext(llGetOwner(), "Hello World!", FALSE, TRUE);
    }
}
</pre>
