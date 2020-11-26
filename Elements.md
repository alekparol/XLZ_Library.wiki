# Preliminary Definitions

**Machine Code**: This is the most well-defined one. It is code that uses the byte-code instructions which your processor (the physical piece of metal that does the actual work) understands and executes directly. All other code must be translated or transformed into machine code before your machine can execute it.
  
**Native Code**: This term is sometimes used in places where machine code (see above) is meant. However, it is also sometimes used to mean unmanaged code (see below).
  
**Unmanaged Code** and **Managed Code**: Unmanaged code refers to code written in a programming language such as C or C++, which is compiled directly into machine code.It contrasts with managed code, which is written in C#, VB.NET, Java, or similar, and executed in a virtual environment (such as .NET or the JavaVM) which kind of “simulates” a processor in software.The main difference is that managed code “manages” the resources (mostly the memory allocation) for you by employing garbage collection and by keeping references to objects opaque. Unmanaged code is the kind of code that requires you to manually allocate and de-allocate memory, sometimes causing memory leaks (when you forget to de-allocate) and sometimes segmentation faults (when you de-allocate too soon). Unmanaged also usually implies there are no run-time checks for common errors such as null-pointer dereferencing or array bounds overflow.
  
Those definitions are taken from [Stack Overflow](https://stackoverflow.com/questions/3434202/what-is-the-difference-between-native-code-machine-code-and-assembly-code). If you find more suitable one, please change it. 

Attributes: [The Whole list of Attributes used in XLZ files and those supported by Xliff 1.0 should be created on other page with examples of usage]

1. id - The id attribute is used in many elements, usually as a unique reference to the original corresponding format for the given element.
                 Default value is empty string whereas value should be alpha numeric without spaces. 
2. rid - Reference Identifier - The rid attribute is used to link different elements that are related. For example, a reference to its definition, or paragraphs belonging to the same group, etc.
                Default value is empty string whereas value should be alpha numeric without spaces. 
3. ctype - Content Type - The type attribute specifies the content and the type of resource or style of the data of a given element. For example, to define if it is a label, or a menu item in the case of resource-type data, or the style in the case of document-related data.
                Default value is empty string whereas value should be string name for the attribute like: bold (bold or strong text), font (text with font size, font face, color changes etc. ), italic (italicized text), link (hypertext), underlined (underlined text).
4. ts - Tool-Specific Data - The ts attribute allows you to include short data understood by a specific toolset. 
                Default value is empty string whereas value should be string name not specified by the standard as it is tool specific. 
5. crc - A private crc value used to verify data as it is returned to the producer. The generation and verification of this number is tool-specific.
6. pos - The beginning or end of an isolated tag. There is no default value for this attribute. It should have only two possible values - "open" or "close" as a reference of opening or closing of given isolated tag.
7. assoc - Association - of a <ph> with the text prior or after. Default value is null whereas value should be alphanumerical.
8. equiv-text - Indicates the equivalent text to substitute in place of an inline tag. It is useful for inserting whitespace or other content in place of markup to facilitate consistent word counting. The equiv-text attribute is also useful for ensuring consistent round trip conversion between native resource formats and XLIFF content, for example the resource string "F&ile" converts to the following XLIFF: "F<x id='1' ctype='x-akey' equiv-text=''/>ile" to preserve the underlying translatable content. There is no default value for this argument whereas values should be alphanumerical. 

Libraries used:
System.Xml;

# Introduction

On this page, we will focus on specific group of Xliff elements. Those elements are Xliff nodes denoted by:

* `<bpt>`
* `<ept>`
* `<it>`
* `<ph>`

Those elements were introduced by Xliff 1.0 standard and are in usage up to this day. So up to the newest Xliff version which is Xliff 2.1. Those tags have very important functionality for the translation process. This functionality will be described on this very page as those elements are also a part of the XLZ standard. 

Lets look on the general `<trans-unit>` node structure from Xliff 1.0 [documentation](https://www.oasis-open.org/committees/xliff/documents/contribution-xliff-20010530.htm)     

       <trans-unit>*

             |     |

             |     +---- <source> & <target>

             |     |     |

             |     |     +---- <bpt>* or <ept>* or <ph>* or <it>*

             |     |     |     |

             |     |     |     +---- <sub>*

             |     |     |           |

             |     |     |           +---- <bpt>* or <ept>* or <ph>* or <it>*

             |     |     |           |

             |     |     |           +---- <g>* or <mrk>*

             |     |     |           |

             |     |     |           +---- <x/>* or <bx/>* or <ex/>*

             |     |     |

             |     |     +---- <g>* or <mrk>*

             |     |     |     |

             |     |     |     +---- <bpt>* or <ept>* or <ph>* or <it>*

             |     |     |     |

             |     |     |     +---- <g>* or <mrk>*

             |     |     |     |

             |     |     |     +---- <x/>* or <bx/>* or <ex/>*

             |     |     |

             |     |     +---- <x/>* or <bx/>* or <ex/>*


As we can see `<bpt>`, `<ept>`, `<it>` and `<ph>` elements are child nodes for `<source>` or `<target>` nodes or can be child elements of `<sub>`, `<g>` or `<mrk>`. We will not discuss those additional possibilities as in XLZ files mostly only first case matters. So we are taking into account much simpler Xliff file structure, as displayed below.

        <trans-unit>*

             |     |

             |     +---- <source> & <target>

             |     |     |

             |     |     +---- <bpt>* or <ept>* or <ph>* or <it>*


Knowing the structure of the elements we are concerned with, we will describe extensively they properties, usage in XLZ files and our implementation in this very project.


## Begin Paired Tag

**Bpt** class was created to model a structure of the `<bpt></bpt>` elements. It, as we can read from Xliff [documentation](https://www.oasis-open.org/committees/xliff/documents/contribution-xliff-20010530.htm) stands for "begin paired tag" and is coupled with corresponding `<ept>` element. More information from documentation:

> "The <bpt> element is used to delimit the beginning of a paired sequence of native codes. Each <bpt> has a corresponding <ept> element within the segment."

Thus, `<bpt></bpt>` nodes are delimiting sequence of native code which is contained in the file converted to XLZ. For example source file is in the XML format and the segment for translation is:

`<p><strong>Provide training to 25 million farmers on soil health, nutrient and water stewardship, and productivity best practices by 2030.</strong></p>`

The **native code** here has few layers:
* `<p><strong>`
1. `<p>`
2. `<strong>`
* `</strong></p>`
1.  `</strong>`
2.  `</p>`


By using `<bpt>` nodes we can delimit all **native code** occurances on the lowest level and moreover provides a way to connect beginning of each **native code** occurance with its closure using corresponding `<ept>` tag. But this will described later. For now lets focus on the abstracted `<bpt>` elements. Each `<bpt>` element represents beginning of each sequence of **native code**. Therefore `<p>` is represented in XLZ file by:

`<bpt id="1">&lt;p&gt;</bpt>`

According to the [documentation](https://www.oasis-open.org/committees/xliff/documents/contribution-xliff-20010530.htm), `<bpt>` element can contain below listed attributes:

Required Attributes:
* `id`;

Optional Attributes:
* `rid`;
* `ctype`;
* `ts`;
* `crc`;

Moreover, `<bpt>` delimits a sequence of **native code** or `<sub>` elements. Having this said, our class for modelling `<bpt>` element is structured analogously to meets listed conditions.

Fields:
* `XmlNode xmlBptNode` to store `<bpt>` `XmlNode` with its `XmlAttributes`;
* `XmlAttributeCollection xmlBptAttributeCollection` to store the collection of attributes of the `xmlBptNode`;
* `string bptId` to store string value of the `id` attribute; 
* `string bptContent` to store native code contained between `<bpt><\bpt>` tags.
   
Properties:
* `XmlNode GetXmlNode` to return the `xmlBptNode`;
* `int GetId` to return integer value of the "id" attribute;
* `string GetContent` to return string value of the content contained between `<bpt></bpt>` tags.

Methods:
* `int GetAttributesCount()` to return integer value that indicates the number of attributes contained in the `XmlNode`. Returns -1 if the list of `XmlAttributes` is null;
* `int IsAttributeContained(string attributeName)` to return integer value that indicates whether attribute of a `attributeName` is contained in the `XmnlAttribute` list or not. Returns 1 if is, 0 if not and -1 if `XmlAttributeList` is empty or null; 
* `XmlAttribute GetXmlAttribute(string attributeName)` to return `XmlAttribute` value for the given `attributeName`. If there is no attribute of that name in the `XmlAttributeList` (or the list is empty) method returns null; 
* `string GetXmlAttributeValue(string attributeName)` to return string value of the attribute of the given name. This method works in a same way as `GetXmlAttribute(string attributeName)` but returns empty string if there is no attribute of a given name;
* `XmlAttribute GetRidAttribute()` is `GetXmlAttributeValue(string attributeName)` implementation where `attributeName = "rid"`;
* `XmlAttribute GetCtypeAttribute()` is `GetXmlAttributeValue(string attributeName)` implementation where `attributeName = "ctype"`;
* `XmlAttribute GetTsAttribute()` is `GetXmlAttributeValue(string attributeName)` implementation where `attributeName = "ts"`;
* `XmlAttribute GetCrcAttribute()` is `GetXmlAttributeValue(string attributeName)` implementation where `attributeName = "crc"`.


Constructors:
* Empty constructor to set all fields to `null`;
* Constructor to which `XmlNode` is passed with `<bpt>` node. 
 		
  Class for modeling should not permit to:
  
# End Paired Tag

**Ept** class was created to model a structure of the `<ept></ept>` elements. `<ept>` nodes, as we can read from Xliff [documentation](https://www.oasis-open.org/committees/xliff/documents/contribution-xliff-20010530.htm) stands for "end paired tag" and is coupled with corresponding `<bpt>` element. More information from documentation:

> "The <ept> element is used to delimit the end of a paired sequence of native codes. Each <ept> has a corresponding <bpt> element within the segment." 

Thus, `<ept></ept>`, as `<bpt></bpt>` nodes, are delimiting sequence of native code which is contained in the file converted to XLZ. For example source file is in the XML format and the segment for translation is:

`<p><strong>Provide training to 25 million farmers on soil health, nutrient and water stewardship, and productivity best practices by 2030.</strong></p>`

The **native code** here has few layers:
* `<p><strong>`
1. `<p>`
2. `<strong>`
* `</strong></p>`
1.  `</strong>`
2.  `</p>`


By using `<ept>` nodes we can delimit all **native code** ending occurances on the lowest level and moreover provides a way to connect beginning of each **native code** ending sequence with its beginning using corresponding `<bpt>` tag. Each `<ept>` element represents ending of each sequence of **native code**. Therefore `</strong>` is represented in XLZ file by:

`<ept id="2">&lt;/strong&gt;</ept>`
 
According to the [documentation](https://www.oasis-open.org/committees/xliff/documents/contribution-xliff-20010530.htm), `<ept>` element can contain below listed attributes:

Required Attributes:
* `id`;

Optional Attributes:
* `rid`;
* `ctype`;
* `ts`;
* `crc`;

Moreover, `<ept>` delimits a sequence of **native code** or `<sub>` elements. Having this said, our class for modelling `<ept>` element is structured analogously to meets listed conditions.

Fields:
* `XmlNode xmlEptNode` to store <ept> XmlNode with its XmlAttributes;
* `XmlAttributeCollection xmlEptAttributeCollection` to store the collection of attributes of the xmlEptNode;
* `string eptId` to store string value of the id;
* `string eptContent` to store native code contained between <ept><\ept> tags.
   
Properties:
* `XmlNode GetXmlNode` to return the `xmlEptNode`;
* `int GetId` to return integer value of the `id` attribute;
* `string GetContent` to return string value of the content contained between `<ept></ept>` tags.

Methods:
* `int GetAttributesCount()` to return `int` value that indicates the number of attributes contained in the `XmlNode`. Returns -1 if the list of `XmlAttributes` is null;
* `int IsAttributeContained(string attributeName)` to return `int` value that indicates whether attribute of a `attributeName` is contained in the `XmnlAttribute` list or not. Returns 1 if is, 0 if not and -1 if `XmlAttributeList` is empty or null; 
* `XmlAttribute GetXmlAttribute(string attributeName)` to return `XmlAttribute` value for the given `attributeName`. If there is no attribute of that name in the `XmlAttributeList` (or the list is empty) method returns null; 
* `string GetXmlAttributeValue(string attributeName)` to return string value of the attribute of the given name. This method works in a same way as `GetXmlAttribute(string attributeName)` but returns empty string if there is no attribute of a given name;
* `XmlAttribute GetRidAttribute()` is `GetXmlAttributeValue(string attributeName)` implementation where `attributeName = "rid"`;
* `XmlAttribute GetCtypeAttribute()` is `GetXmlAttributeValue(string attributeName)` implementation where `attributeName = "ctype"`;
* `XmlAttribute GetTsAttribute()` is `GetXmlAttributeValue(string attributeName)` implementation where `attributeName = "ts"`;
* `XmlAttribute GetCrcAttribute()` is `GetXmlAttributeValue(string attributeName)` implementation where `attributeName = "crc"`.


Constructors:
* Empty constructor to set all fields to `null`;
* Constructor to which `XmlNode` is passed with `<ept>` node. 

# Isolated Tag

**It** class was created to model a structure of the `<it></it>` elements. This name, as we can read from Xliff [documentation](https://www.oasis-open.org/committees/xliff/documents/contribution-xliff-20010530.htm) stands for "isolated tag". More information from documentation:

> "The <it> element is used to delimit a beginning/ending sequence of native codes that does not have its corresponding ending/beginning within the segment."

Thus, `<it></it>` as `<bpt></bpt>` or `<ept></ept>` nodes, are delimiting sequence of native code which is contained in the file converted to XLZ. But what differs isolated tag, in theory, is the fact there is no corresponding beginning/ending. For example source file is in the XML format and the segment for translation is:

`<p>We’re committed to enriching the lives of those who produce. Nous avons établi des objectifs visant à améliorer les moyens de subsistance et les opérations des agriculteurs, tout en conservant les ressources et en préservant les terres. Our 10-year commitments will provide tools and training to increase yield stability, optimize inputs, and improve climate resilience.</p>`

The **native code** here has two layers:
* `<p>`
* `</p>`

As the first sentence is isolated segment if we assume a proper segmentation, thus we the first segment of this part of text is:

`<p>We’re committed to enriching the lives of those who produce.`

If used parser contains a rule to lock tags like `<p>`, this element is represented by `<bpt></bpt>`node. In other case this tag is displayed by default as a text for translation. If we choose to lock it after conversion to XLZ, it can be done with TiLT. Therefore there are two possibile cases:

1. `<p>` is delimetered by `<bpt></bpt>` tags;
2. `<p>` is a plain text for translation. 

If we use TiLT then in the first case, even if we don't chose to lock `<p>` once again, it will be automatically locked by TiLT as isolated tag because within one segment there is no closure of this tag. Therefore It will look like below:

`<it id="2" pos="open" tilt:origid="1">&lt;p&gt;</it>We’re committed to enriching the lives of those who produce.`

If we use TiLT in the second case, the result will be the same if we choose to lock all tags or `<p>` tags.

In the situation when the previous stated segment would be:

`<p>We’re committed to enriching the lives of those who produce </p>. 

In the first case `<bpt></bpt>` would not be changed into `<it></it>` as there is a closure of the tag within the same segment. 
In the second case: [To check].

According to the [documentation](https://www.oasis-open.org/committees/xliff/documents/contribution-xliff-20010530.htm), `<it>` element can contain below listed attributes:

Required Attributes:
* `id`;
* `pos`;

Optional Attributes:
* `rid`;
* `ctype`;
* `ts`;
* `crc`;

Moreover, `<it>` delimits a sequence of **native code** or `<sub>` elements. Having this said, our class for modelling `<it>` element is structured analogously to meets listed conditions.

Fields:
* `XmlNode xmlItNode` to store `<it>` `XmlNode` with its `XmlAttributes`;
* `XmlAttributeCollection xmlItAttributeCollection` to store the collection of attributes of the `xmlItNode`;
* `string itId` to store string value of the `id`;
* `string itContent` to store native code contained between `<it><\it>` tags.
   
Properties:
* `XmlNode GetXmlNode` to return the `xmlItNode`;
* `int GetId` to return integer value of the `id` attribute;
* `string GetPos` to return string value of the `pos` attribute;
* `string GetContent` to return string value of the content contained between `<it></it>` tags.

Methods:
* `int GetAttributesCount()` to return `int` value that indicates the number of attributes contained in the `XmlNode`. Returns -1 if the list of `XmlAttributes` is null;
* `int IsAttributeContained(string attributeName)` to return `int` value that indicates whether attribute of a `attributeName` is contained in the `XmnlAttribute` list or not. Returns 1 if is, 0 if not and -1 if `XmlAttributeList` is empty or null; 
* `XmlAttribute GetXmlAttribute(string attributeName)` to return `XmlAttribute` value for the given `attributeName`. If there is no attribute of that name in the `XmlAttributeList` (or the list is empty) method returns null; 
* `string GetXmlAttributeValue(string attributeName)` to return string value of the attribute of the given name. This method works in a same way as `GetXmlAttribute(string attributeName)` but returns empty string if there is no attribute of a given name;
* `XmlAttribute GetRidAttribute()` is `GetXmlAttributeValue(string attributeName)` implementation where `attributeName = "rid"`;
* `XmlAttribute GetCtypeAttribute()` is `GetXmlAttributeValue(string attributeName)` implementation where `attributeName = "ctype"`;
* `XmlAttribute GetTsAttribute()` is `GetXmlAttributeValue(string attributeName)` implementation where `attributeName = "ts"`;
* `XmlAttribute GetCrcAttribute()` is `GetXmlAttributeValue(string attributeName)` implementation where `attributeName = "crc"`.

Constructors:
* Empty constructor to set all fields to `null`;
* Constructor to which `XmlNode` is passed with `<it>` node.  
 
 # Place Holder

**Ph** class was created to model a structure of the `<ph></ph>` elements. This name, as we can read from Xliff [documentation](https://www.oasis-open.org/committees/xliff/documents/contribution-xliff-20010530.htm) stands for "place holder". More information from documentation:

> "The <ph> element is used to delimit a sequence of native stand-alone codes in the segment."

Thus, `<ph></ph>` as `<bpt></bpt>`, `<ept></ept>` or `<it></it>` nodes, are delimiting sequence of native code which is contained in the file converted to XLZ. But what differs place holder from begin/end paired tag is that it behaves just like isolated tag, but for the native code sequence which has begining and ending in the same place or isn't bounded at all. For example source file is in the XML format and the segment for translation is:
 
`{&quot;itemHeader&quot;:&quot;Provide Training to Farmers&quot;,&quot;itemDetail&quot;:&quot;<p><strong>Provide training to 25 million farmers on soil health, nutrient and water stewardship, and productivity best practices by 2030.</strong></p>`

The **native code** here has few layers:
* `{&quot;itemHeader&quot;:&quot;`
* `&quot;`
* `&quot;itemDetail&quot;:&quot;`
* `<p><strong>`
* `</strong></p>`

A segment in converted XLZ file from this string would look like below:

`<ph equiv-text="{&quot;itemHeader&quot;:" id="3" tilt:type="do-not-translate">{&amp;quot;itemHeader&amp;quot;:</ph><ph equiv-text="&quot;Provide Training to Farmers&quot;,&quot;itemDetail&quot;:&quot;" id="4" tilt:type="do-not-translate">&amp;quot;Provide Training to Farmers&amp;quot;,&amp;quot;itemDetail&amp;quot;:&amp;quot;</ph><bpt id="1">&lt;p&gt;</bpt><bpt id="2">&lt;strong&gt;</bpt>Provide training to 25 million farmers on soil health, nutrient and water stewardship, and productivity best practices by 2030.<ept id="2">&lt;/strong&gt;</ept><ept id="1">&lt;/p&gt;</ept>`

Let's analyze first `<ph></ph>` node here. That is:

`<ph equiv-text="{&quot;itemHeader&quot;:" id="3" tilt:type="do-not-translate">{&amp;quot;itemHeader&amp;quot;:</ph>`

It is easy to spot that the native code `{&quot;itemHeader&quot;:` 

According to the [documentation](https://www.oasis-open.org/committees/xliff/documents/contribution-xliff-20010530.htm), `<it>` element can contain below listed attributes:

Required Attributes:
* `id`

Optional Attributes:
* `ctype`
* `ts`
* `crc`
* `assoc`
* `equiv-test`

Moreover, `<it>` delimits a sequence of **native code** or `<sub>` elements. Having this said, our class for modelling `<it>` element is structured analogously to meets listed conditions.

Fields:
* `XmlNode xmlItNode` to store `<it>` `XmlNode` with its `XmlAttributes`;
* `XmlAttributeCollection xmlItAttributeCollection` to store the collection of attributes of the `xmlItNode`;
* `string itId` to store string value of the `id`;
* `string itContent` to store native code contained between `<it><\it>` tags.
   
Properties:
* `XmlNode GetXmlNode` to return the `xmlItNode`;
* `int GetId` to return integer value of the `id` attribute;
* `string GetContent` to return string value of the content contained between `<ph></ph>` tags.

Methods:
* `int GetAttributesCount()` to return `int` value that indicates the number of attributes contained in the `XmlNode`. Returns -1 if the list of `XmlAttributes` is null;
* `int IsAttributeContained(string attributeName)` to return `int` value that indicates whether attribute of a `attributeName` is contained in the `XmnlAttribute` list or not. Returns 1 if is, 0 if not and -1 if `XmlAttributeList` is empty or null; 
* `XmlAttribute GetXmlAttribute(string attributeName)` to return `XmlAttribute` value for the given `attributeName`. If there is no attribute of that name in the `XmlAttributeList` (or the list is empty) method returns null; 
* `string GetXmlAttributeValue(string attributeName)` to return string value of the attribute of the given name. This method works in a same way as `GetXmlAttribute(string attributeName)` but returns empty string if there is no attribute of a given name;
* `XmlAttribute GetRidAttribute()` is `GetXmlAttributeValue(string attributeName)` implementation where `attributeName = "rid"`;
* `XmlAttribute GetCtypeAttribute()` is `GetXmlAttributeValue(string attributeName)` implementation where `attributeName = "ctype"`;
* `XmlAttribute GetTsAttribute()` is `GetXmlAttributeValue(string attributeName)` implementation where `attributeName = "ts"`;
* `XmlAttribute GetCrcAttribute()` is `GetXmlAttributeValue(string attributeName)` implementation where `attributeName = "crc"`.

Constructors:
* Empty constructor to set all fields to `null`;
* Constructor to which `XmlNode` is passed with `<ept>` node.
  
Notes:
1. From the Xliff version 1.1. above <bpt><ept> nodes are paired by "rid" attribute, which is used in version 1.0. but this is not required.
[id value should be always integer in the case of bpt tags]
2. `<it></it>` nodes have corresponding beginning/ending in XLZ files.
  - In our case <ph></ph> delimits mostly native code parts of the segments locked by TiLT. Like in the example: 
   <ph equiv-text="&quot;}" id="1" tilt:type="do-not-translate">&amp;quot;}</ph>
  - equiv-text attribute is valid from Xliff v.1.2. up. But from some reason TiLT is behaving like the Xliff 1.0. is Xliff 1.2. 
