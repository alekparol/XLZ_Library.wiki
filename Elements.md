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

             |     +---- <source>1 & <target>?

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
# bpt

 This class intended use is to model structure of the <bpt></bpt> elements of the source/target node. bpt as we can read from Xliff documentation stands for "begin paired tag" and is coupled with ept. 
 
  Documentation Description:
  The <bpt> element is used to delimit the beginning of a paired sequence of native codes. Each <bpt> has a corresponding <ept> element within the segment. 
  
  Notes:
  From the Xliff version 1.1. above <bpt><ept> nodes are paired by "rid" attribute, which is used in version 1.0. but this is not required.
 
  What is the typical for bpt node structure in Xlf file? 
  1.) Required Attributes:
      1.1.) id - The id attribute is used in many elements, usually as a unique reference to the original corresponding format for the given element.
                 Default value is empty string whereas value should be alpha numeric without spaces. 
  2.) Optional Attributes:
      2.1.) rid - Reference identifier - The rid attribute is used to link different elements that are related. For example, a reference to its definition, or paragraphs belonging to the same group, etc.
                Default value is empty string whereas value should be alpha numeric without spaces. 
      2.2.) ctype - Content Type - The type attribute specifies the content and the type of resource or style of the data of a given element. For example, to define if it is a label, or a menu item in the case of resource-type data, or the style in the case of document-related data.
                Default value is empty string whereas value should be string name for the attribute like: bold (bold or strong text), font (text with font size, font face, color changes etc. ), italic (italicized text), link (hypertext), underlined (underlined text).
      2.3.) ts - Tool-specific data - The ts attribute allows you to include short data understood by a specific toolset. 
                Default value is empty string whereas value should be string name not specified by the standard as it is tool specific. 
      2.4.) crc - A private crc value used to verify data as it is returned to the producer. The generation and verification of this number is tool-specific.
                Default value is null whereas value should be numerical. 
  3.) Content which should be native code. 
  
  Definition:
  
  Machine code: This is the most well-defined one. It is code that uses the byte-code instructions which your processor (the physical piece of metal that does the actual work) understands and executes directly. 
  All other code must be translated or transformed into machine code before your machine can execute it.
  
  Native code: This term is sometimes used in places where machine code (see above) is meant. However, it is also sometimes used to mean unmanaged code (see below).
  
  Unmanaged code and managed code: Unmanaged code refers to code written in a programming language such as C or C++, which is compiled directly into machine code.
  It contrasts with managed code, which is written in C#, VB.NET, Java, or similar, and executed in a virtual environment (such as .NET or the JavaVM) which kind of “simulates” a processor in software.
  The main difference is that managed code “manages” the resources (mostly the memory allocation) for you by employing garbage collection and by keeping references to objects opaque. 
  Unmanaged code is the kind of code that requires you to manually allocate and de-allocate memory, sometimes causing memory leaks (when you forget to de-allocate) and sometimes segmentation faults (when you de-allocate too soon).
  Unmanaged also usually implies there are no run-time checks for common errors such as null-pointer dereferencing or array bounds overflow.
  
  This definition is taken from https://stackoverflow.com/questions/3434202/what-is-the-difference-between-native-code-machine-code-and-assembly-code. If you find more suitable, please change it. 
  
  Class for modelling should contain:
  1.) XmlNode xmlBptNode field to store <bpt> XmlNode with its XmlAttributes;
  2.) XmlAttributeCollection xmlBptAttributeCollection field to store the collection of attributes of the xmlBprNode;
  3.) String bpId field to store string value of the id; [id value should be always integer in the case of bpt tags]
  4.) String bptcontent field to store native code contained between <bpt><\bpt> tags. [Or <sub> elements which we will not model at the time]
  
  Class for modelling should permit to:
  1.) Use Properties:
       1.1.) GetXmlNode to return the xmlBptNode;
       1.2.) GetId to return string value of the "id" attribute;
       1.3.) GetContent to return string value of the content contained between <bpt></bpt> tags.
  2.) Use Methods:
       2.1.) GetAttributesCount() to return the int value that indicates the number of attributes contained in bpt XmlNode. Returns -1 if the list of XmlAttributes is null. 
       2.2.) IsAttributeContained(string attributeName) to return the int value that indicates whether attirbute of a attributeName is contained in the XmnlAttribute list or not. Returns 1 if is, 0 if not and -1 if XmlAttributeList is empty or null. 
       2.3.) GetXmlAttribute(string attributeName) to return XmlAttribute value for the given attributeName. If there is no attribute of that name in the XmlAttributeList (or the list is empty) method returns null. 
       2.4.) GetXmlAttributeValue(string attributeName) to return string value of the attribute of the given name. This method works in a same way as GetXmlAttribute(string attributeName) but returns empty string if there is no attribute of a given name.
  3.) Use Constructors:
       1.1.) Empty constructor to set all fields to null;
       1.2.) Constructor to which XmlNode is passed with bpt node. 
 		
  Class for modeling should not permit to:
  
 
 /

# ept

 This class intended use is to model structure of the <ept></ept> elements of the source/target node. ept as we can read from Xliff documentation stands for "end paired tag" and is coupled with bpt. 
 
  Documentation Description:
  The <ept> element is used to delimit the end of a paired sequence of native codes. Each <ept> has a corresponding <bpt> element within the segment. 
  
  Notes:
  From the Xliff version 1.1. above <bpt><ept> nodes are paired by "rid" attribute, which is used in version 1.0. but this is not required.
 
  What is the typical for ept node structure in Xlf file? 
  1.) Required Attributes:
     1.1.) id - The id attribute is used in many elements, usually as a unique reference to the original corresponding format for the given element.
                Default value is empty string whereas value should be alpha numeric without spaces. 
  2.) Optional Attributes:
     2.1.) rid - Reference identifier - The rid attribute is used to link different elements that are related. For example, a reference to its definition, or paragraphs belonging to the same group, etc.
                Default value is empty string whereas value should be alpha numeric without spaces. 
     2.2.) ctype - Content Type - The type attribute specifies the content and the type of resource or style of the data of a given element. For example, to define if it is a label, or a menu item in the case of resource-type data, or the style in the case of document-related data.
                Default value is empty string whereas value should be string name for the attribute like: bold (bold or strong text), font (text with font size, font face, color changes etc. ), italic (italicized text), link (hypertext), underlined (underlined text).
     2.3.) ts - Tool-specific data - The ts attribute allows you to include short data understood by a specific toolset. 
                Default value is empty string whereas value should be string name not specified by the standard as it is tool specific. 
     2.4.) crc - A private crc value used to verify data as it is returned to the producer. The generation and verification of this number is tool-specific.
                Default value is null whereas value should be numerical. 
  3.) Content which should be native code. 
  
  Definition:
  
  Machine code: This is the most well-defined one. It is code that uses the byte-code instructions which your processor (the physical piece of metal that does the actual work) understands and executes directly. 
  All other code must be translated or transformed into machine code before your machine can execute it.
  
  Native code: This term is sometimes used in places where machine code (see above) is meant. However, it is also sometimes used to mean unmanaged code (see below).
  
  Unmanaged code and managed code: Unmanaged code refers to code written in a programming language such as C or C++, which is compiled directly into machine code.
  It contrasts with managed code, which is written in C#, VB.NET, Java, or similar, and executed in a virtual environment (such as .NET or the JavaVM) which kind of “simulates” a processor in software.
  The main difference is that managed code “manages” the resources (mostly the memory allocation) for you by employing garbage collection and by keeping references to objects opaque. 
  Unmanaged code is the kind of code that requires you to manually allocate and de-allocate memory, sometimes causing memory leaks (when you forget to de-allocate) and sometimes segmentation faults (when you de-allocate too soon).
  Unmanaged also usually implies there are no run-time checks for common errors such as null-pointer dereferencing or array bounds overflow.
  
  This definition is taken from https://stackoverflow.com/questions/3434202/what-is-the-difference-between-native-code-machine-code-and-assembly-code. If you find more suitable, please change it. 
  
  Class for modelling should contain:
  1.) XmlNode xmlEptNode field to store <ept> XmlNode with its XmlAttributes;
  2.) XmlAttributeCollection xmlEptAttributeCollection field to store the collection of attributes of the xmlEptNode;
  3.) String epId field to store string value of the id; [id value should be always integer in the case of ept tags]
  4.) String eptcontent field to store native code contained between <ept><\ept> tags. [Or <sub> elements which we will not model at the time]
  
  Class for modelling should permit to:
  1.) Use Properties:
       1.1.) GetXmlNode to return the xmlEptNode;
       1.2.) GetId to return string value of the "id" attribute;
       1.3.) GetContent to return string value of the content contained between <ept></ept> tags.
  2.) Use Methods:
       2.1.) GetAttributesCount() to return the int value that indicates the number of attributes contained in ept XmlNode. Returns -1 if the list of XmlAttributes is null. 
       2.2.) IsAttributeContained(string attributeName) to return the int value that indicates whether attirbute of a attributeName is contained in the XmnlAttribute list or not. Returns 1 if is, 0 if not and -1 if XmlAttributeList is empty or null. 
       2.3.) GetXmlAttribute(string attributeName) to return XmlAttribute value for the given attributeName. If there is no attribute of that name in the XmlAttributeList (or the list is empty) method returns null. 
       2.4.) GetXmlAttributeValue(string attributeName) to return string value of the attribute of the given name. This method works in a same way as GetXmlAttribute(string attributeName) but returns empty string if there is no attribute of a given name.
  3.) Use Constructors:
       1.1.) Empty constructor to set all fields to null;
       1.2.) Constructor to which XmlNode is passed with ept node. 
 		
  Class for modeling should not permit to:
  
 
 /

# it

 This class intended use is to model structure of the <it></it> elements of the source/target node. it as we can read from Xliff documentation stands for "isolated tag". 
 
  Documentation Description:
  The <it> element is used to delimit a beginning/ending sequence of native codes that does not have its corresponding ending/beginning within the segment.
 
  Note:
  In our case <it></it> delimits mostly parts of the segments locked by TiLT. Like in the example: 
  <it id="13" pos="close" tilt:origid="10">&lt;/p&gt;</it>
 
  What is the typical for it node structure in Xlf file? 
  1.) Required Attributes:
      1.1.) id - The id attribute is used in many elements, usually as a unique reference to the original corresponding format for the given element.
                 Default value is empty string whereas value should be alpha numeric without spaces.            
      1.2.) pos - The beginning or end of an isolated tag.
                 There is no default value for this attribute. It should have only two possible values - "open" or "close" as a reference of opening or closing of given isolated tag.
  2.) Optional Attributes:
      2.1.) rid - Reference identifier - The rid attribute is used to link different elements that are related. For example, a reference to its definition, or paragraphs belonging to the same group, etc.
                Default value is empty string whereas value should be alpha numeric without spaces. 
     2.2.) ctype - Content Type - The type attribute specifies the content and the type of resource or style of the data of a given element. For example, to define if it is a label, or a menu item in the case of resource-type data, or the style in the case of document-related data.
                Default value is empty string whereas value should be string name for the attribute like: bold (bold or strong text), font (text with font size, font face, color changes etc. ), italic (italicized text), link (hypertext), underlined (underlined text).
     2.3.) ts - Tool-specific data - The ts attribute allows you to include short data understood by a specific toolset. 
                Default value is empty string whereas value should be string name not specified by the standard as it is tool specific. 
     2.4.) crc - A private crc value used to verify data as it is returned to the producer. The generation and verification of this number is tool-specific.
                Default value is null whereas value should be numerical. 
  3.) Content which should be native code or zero or more <sub> elements.  
  
  Definition:
  
  Machine code: This is the most well-defined one. It is code that uses the byte-code instructions which your processor (the physical piece of metal that does the actual work) understands and executes directly. 
  All other code must be translated or transformed into machine code before your machine can execute it.
  
  Native code: This term is sometimes used in places where machine code (see above) is meant. However, it is also sometimes used to mean unmanaged code (see below).
  
  Unmanaged code and managed code: Unmanaged code refers to code written in a programming language such as C or C++, which is compiled directly into machine code.
  It contrasts with managed code, which is written in C#, VB.NET, Java, or similar, and executed in a virtual environment (such as .NET or the JavaVM) which kind of “simulates” a processor in software.
  The main difference is that managed code “manages” the resources (mostly the memory allocation) for you by employing garbage collection and by keeping references to objects opaque. 
  Unmanaged code is the kind of code that requires you to manually allocate and de-allocate memory, sometimes causing memory leaks (when you forget to de-allocate) and sometimes segmentation faults (when you de-allocate too soon).
  Unmanaged also usually implies there are no run-time checks for common errors such as null-pointer dereferencing or array bounds overflow.
  
  This definition is taken from https://stackoverflow.com/questions/3434202/what-is-the-difference-between-native-code-machine-code-and-assembly-code. If you find more suitable, please change it. 
  
  Class for modelling should contain:
  1.) XmlNode xmlItNode field to store <it> XmlNode with its XmlAttributes;
  2.) XmlAttributeCollection xmlItAttributeCollection field to store the collection of attributes of the xmlItNode;
  3.) String itId field to store string value of the id; [id value should be always integer in the case of it tags]
  4.) String itcontent field to store native code contained between <it><\it> tags. [Or <sub> elements which we will not model at the time]
  
  Class for modelling should permit to:
  1.) Use Properties:
       1.1.) GetXmlNode to return the xmlItNode;
       1.2.) GetId to return string value of the "id" attribute;
       1.3.) GetPos to return string value of the "pos" attribute;
       1.4.) GetContent to return string value of the content contained between <it></it> tags.
  2.) Use Methods:
       2.1.) GetAttributesCount() to return the int value that indicates the number of attributes contained in it XmlNode. Returns -1 if the list of XmlAttributes is null. 
       2.2.) IsAttributeContained(string attributeName) to return the int value that indicates whether attirbute of a attributeName is contained in the XmnlAttribute list or not. Returns 1 if is, 0 if not and -1 if XmlAttributeList is empty or null. 
       2.3.) GetXmlAttribute(string attributeName) to return XmlAttribute value for the given attributeName. If there is no attribute of that name in the XmlAttributeList (or the list is empty) method returns null. 
       2.4.) GetXmlAttributeValue(string attributeName) to return string value of the attribute of the given name. This method works in a same way as GetXmlAttribute(string attributeName) but returns empty string if there is no attribute of a given name.
  3.) Use Constructors:
       1.1.) Empty constructor to set all fields to null;
       1.2.) Constructor to which XmlNode is passed with it node. 
 		
  Class for modeling should not permit to:
  
 # ph

/ This class intended use is to model structure of the <ph></ph> elements of the source/target node. ph as we can read from Xliff documentation stands for "place holder". 
 
  Documentation Description:
  The <ph> element is used to delimit a sequence of native stand-alone codes in the segment.
 
  Notes:
  - In our case <ph></ph> delimits mostly native code parts of the segments locked by TiLT. Like in the example: 
   <ph equiv-text="&quot;}" id="1" tilt:type="do-not-translate">&amp;quot;}</ph>
  - equiv-text attribute is valid from Xliff v.1.2. up. But from some reason TiLT is behaving like the Xliff 1.0. is Xliff 1.2. 
   
  What is the typical for ph node structure in Xlf file? 
  1.) Required Attributes:
      1.1.) id - The id attribute is used in many elements, usually as a unique reference to the original corresponding format for the given element.
                 Default value is empty sting whereas value should be alpha numeric wphhout spaces.            
  2.) Optional Attributes:
     2.1.) ctype - Content Type - The type attribute specifies the content and the type of resource or style of the data of a given element. For example, to define if it is a label, or a menu item in the case of resource-type data, or the style in the case of document-related data.
                Default value is empty string whereas value should be string name for the attribute like: bold (bold or strong text), font (text with font size, font face, color changes etc. ), italic (italicized text), link (hypertext), underlined (underlined text).
     2.2.) ts - Tool-specific data - The ts attribute allows you to include short data understood by a specific toolset. 
                Default value is empty string whereas value should be string name not specified by the standard as it is tool specific. 
     2.3.) crc - A private crc value used to verify data as it is returned to the producer. The generation and verification of this number is tool-specific.
                Default value is null whereas value should be numerical. 
     2.4.) assoc - Association - of a <ph> with the text prior or after.
                Default value is null whereas value should be alphanumerical.
     2.5.) equiv-test - Indicates the equivalent text to substitute in place of an inline tag. It is useful for inserting whitespace or other content in place of markup to facilitate consistent word counting. 
                The equiv-text attribute is also useful for ensuring consistent round trip conversion between native resource formats and XLIFF content, for example the resource string "F&ile" converts to the following XLIFF: "F<x id='1' ctype='x-akey' equiv-text=''/>ile" to preserve the underlying translatable content.
                There is no default value for this argument whereas values should be alphanumerical. 
  3.) Content which should be native code or zero or more <sub> elements.  
  
  Definphion:
  
  Machine code: This is the most well-defined one. Ph is code that uses the byte-code instructions which your processor (the physical piece of metal that does the actual work) understands and executes directly. 
  All other code must be translated or transformed into machine code before your machine can execute ph.
  
  Native code: This term is sometimes used in places where machine code (see above) is meant. However, ph is also sometimes used to mean unmanaged code (see below).
  
  Unmanaged code and managed code: Unmanaged code refers to code written in a programming language such as C or C++, which is compiled directly into machine code.
  It contrasts with managed code, which is written in C#, VB.NET, Java, or similar, and executed in a virtual environment (such as .NET or the JavaVM) which kind of “simulates” a processor in software.
  The main difference is that managed code “manages” the resources (mostly the memory allocation) for you by employing garbage collection and by keeping references to objects opaque. 
  Unmanaged code is the kind of code that requires you to manually allocate and de-allocate memory, sometimes causing memory leaks (when you forget to de-allocate) and sometimes segmentation faults (when you de-allocate too soon).
  Unmanaged also usually implies there are no run-time checks for common errors such as null-pointer dereferencing or array bounds overflow.
  
  This definition is taken from https://stackoverflow.com/questions/3434202/what-is-the-difference-between-native-code-machine-code-and-assembly-code. If you find more suitable, please change it. 
  
  Class for modelling should contain:
  1.) XmlNode xmlPhNode field to store <ph> XmlNode with XmlAttributes;
  2.) XmlAttributeCollection xmlPhAttributeCollection field to store the collection of attributes of the xmlPhNode;
  3.) String phId field to store string value of the id; [id value should be always integer in the case of ph tags]
  4.) String phContent field to store native code contained between <ph><\ph> tags. [Or <sub> elements which we will not model at the time]
  
  Class for modelling should permit to:
  1.) Use Properties:
       1.1.) GetXmlNode to return the xmlPhNode;
       1.2.) GetId to return string value of the "id" attribute;
       1.4.) GetContent to return string value of the content contained between <ph></ph> tags.
  2.) Use Methods:
       2.1.) GetAttributesCount() to return the int value that indicates the number of attributes contained in ph XmlNode. Returns -1 if the list of XmlAttributes is null. 
       2.2.) IsAttributeContained(string attributeName) to return the int value that indicates whether attirbute of a attributeName is contained in the XmnlAttribute list or not. Returns 1 if is, 0 if not and -1 if XmlAttributeList is empty or null. 
       2.3.) GetXmlAttribute(string attributeName) to return XmlAttribute value for the given attributeName. If there is no attribute of that name in the XmlAttributeList (or the list is empty) method returns null. 
       2.4.) GetXmlAttributeValue(string attributeName) to return string value of the attribute of the given name. This method works in a same way as GetXmlAttribute(string attributeName) but returns empty string if there is no attribute of a given name.
  3.) Use Constructors:
       1.1.) Empty constructor to set all fields to null;
       1.2.) Constructor to which XmlNode is passed wphh ph node. 
 		
  Class for modeling should not permit to:
  
 
 /
