AutoFooter is deeply customizable, the script has a lot of options that can be used to generate different footers and to choose the most professional and clear aspect.

You can customize your footer properties changing the following variables

```javascript
// Settings for AutoFooter module.
var fromYear            = 2001;
var showRange           = true;   
var showMiddleChar      = true;
var middleChar          = "-";
var showCopyright       = true;
var copyrightProfile    = 0;
var showTime            = true;
var parseAsParagraph    = false; 
var finalString         = "AutoFooter Inc. All rights reserved.";
```


#### **`fromYear`**
Value type: int<br>
Input range: <= `CurrentYear`<br>
Description: Used to determine range, it's your company foundation year<br><br>

#### **`showRange`**
Value type: boolean<br>
Default state: true<br>
Input range: true, false
Description: Shows a $fromYear - $currentYear range. if false, only currentYear is shown<br><br>

#### **`showMiddleChar`**
Value type: boolean<br>
Default state: true<br>
Input range: true, false
Description: Defines if the middle char should be shown between the two dates<br><br>

#### **`middleChar`**
Value type: String<br>
Default value: "-"<br>
Input range: Infinite<br>
Description: Char shown in the range's middle<br><br>

#### **`showCopyright`**
Value type: boolean<br>
Default state: true<br>
Input range: true, false<br>
Description: If false, no copyright text will be printed<br><br>

#### **`copyrightFormat`**
Value type: int<br>
Default value: 0<br>
Input range: 0, 1, 2, 3<br>
Description: This indicates which copyright text should be shown.<br>
```
0: "©"
1: "Copyright"
2: "Copyright ©"
3: "© Copyright"
```

#### **`showTime`**
Value type: boolean<br>
Default state: true<br>
Input range: true, false<br>
Description: If false, no date will be viewed<br><br>

#### **`parseAsParagraph`**
Value type: boolean<br>
Default state: false<br>
Input range: true, false<br>
Description: Parse the footer text as an html &lt;p&gt; paragraph<br><br>

#### **`finalString`**
Value type: String<br>
Input range: Infinite<br>
Description: String appended to the footer's ending<br><br>
