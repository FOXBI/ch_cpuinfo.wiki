# Original File Information
<b>Location</b> : /usr/syno/synoman/mobile/ui (6.x), /usr/syno/synoman/webman/mapp(not yet 5.x)<br>
<b>Source</b> :  mobile.js / mobile.js.gz(a﻿bove 6.2)﻿

# Find what to change Information(Mobile DSM/Not DSFinder APP)

Depending on the version, `"ds_model")},` is the keyword.

- <b>DSM 6.0/6.1/6.2(6.x)</b>
  > {name: "model",label: _T("common", <b>"ds_model")},</b> -> keyword

# Insert CPU Information Function

Insert information related to "`CPU Information Function & variables`" behind the <b>keyword</b>

This is a way to change the default output value to the desired output value using a function called renderer, 

which is slightly different from the Web version. 

Therefore, you do not change the original value but only change the view.

- <b>DSM 6.x</b><br>
  > {name: "cpu_series",renderer: function(value){var cpu_vendor="`Intel`";var cpu_family="`Xeon`";
  > var cpu_series="`E3-1230 V2`";var cpu_cores="`8 Cores (1 CPU/8 Cores | 8 Threads)`";
  > return Ext.String.format('{0} {1} {2} ({3}Core)', cpu_vendor, cpu_family, cpu_series, cpu_cores);},
  > label: _T("status", "cpu_model_name")},﻿

# Conclusion

"`ch_cpuinfo`" helps you quickly and easily create and insert these variables through system information collection.

DSM 5.x has a different method and is not yet supported.
