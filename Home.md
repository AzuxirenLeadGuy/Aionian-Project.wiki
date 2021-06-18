<a name='assembly'></a>
# Aionian

## Contents

- [Bible](#T-Aionian-Bible 'Aionian.Bible')
  - [#ctor(title,language,aionianEdition,books)](#M-Aionian-Bible-#ctor-System-String,System-String,System-Boolean,System-Collections-Generic-Dictionary{Aionian-BibleBook,Aionian-Book}- 'Aionian.Bible.#ctor(System.String,System.String,System.Boolean,System.Collections.Generic.Dictionary{Aionian.BibleBook,Aionian.Book})')
  - [AionianEdition](#F-Aionian-Bible-AionianEdition 'Aionian.Bible.AionianEdition')
  - [Books](#F-Aionian-Bible-Books 'Aionian.Bible.Books')
  - [Language](#F-Aionian-Bible-Language 'Aionian.Bible.Language')
  - [ShortBookNames](#F-Aionian-Bible-ShortBookNames 'Aionian.Bible.ShortBookNames')
  - [Title](#F-Aionian-Bible-Title 'Aionian.Bible.Title')
  - [Item](#P-Aionian-Bible-Item-Aionian-BibleBook,System-Byte,System-Byte- 'Aionian.Bible.Item(Aionian.BibleBook,System.Byte,System.Byte)')
  - [Item](#P-Aionian-Bible-Item-Aionian-BibleReference- 'Aionian.Bible.Item(Aionian.BibleReference)')
  - [ExtractBible(stream)](#M-Aionian-Bible-ExtractBible-System-IO-StreamReader- 'Aionian.Bible.ExtractBible(System.IO.StreamReader)')
- [BibleBook](#T-Aionian-BibleBook 'Aionian.BibleBook')
- [BibleLink](#T-Aionian-BibleLink 'Aionian.BibleLink')
  - [#ctor()](#M-Aionian-BibleLink-#ctor-System-String,System-String,System-String,System-Boolean- 'Aionian.BibleLink.#ctor(System.String,System.String,System.String,System.Boolean)')
  - [AionianEdition](#F-Aionian-BibleLink-AionianEdition 'Aionian.BibleLink.AionianEdition')
  - [Language](#F-Aionian-BibleLink-Language 'Aionian.BibleLink.Language')
  - [Title](#F-Aionian-BibleLink-Title 'Aionian.BibleLink.Title')
  - [URL](#F-Aionian-BibleLink-URL 'Aionian.BibleLink.URL')
  - [CompareTo(other)](#M-Aionian-BibleLink-CompareTo-Aionian-BibleLink- 'Aionian.BibleLink.CompareTo(Aionian.BibleLink)')
  - [DownloadStream()](#M-Aionian-BibleLink-DownloadStream 'Aionian.BibleLink.DownloadStream')
  - [DownloadStreamAsync(progressChanged,downloadDataCompleted)](#M-Aionian-BibleLink-DownloadStreamAsync-System-Net-DownloadProgressChangedEventHandler,System-Net-DownloadDataCompletedEventHandler- 'Aionian.BibleLink.DownloadStreamAsync(System.Net.DownloadProgressChangedEventHandler,System.Net.DownloadDataCompletedEventHandler)')
  - [Equals(other)](#M-Aionian-BibleLink-Equals-Aionian-BibleLink- 'Aionian.BibleLink.Equals(Aionian.BibleLink)')
  - [Equals(obj)](#M-Aionian-BibleLink-Equals-System-Object- 'Aionian.BibleLink.Equals(System.Object)')
  - [GetAllUrlsFromWebsite()](#M-Aionian-BibleLink-GetAllUrlsFromWebsite 'Aionian.BibleLink.GetAllUrlsFromWebsite')
  - [GetHashCode()](#M-Aionian-BibleLink-GetHashCode 'Aionian.BibleLink.GetHashCode')
  - [ToString()](#M-Aionian-BibleLink-ToString 'Aionian.BibleLink.ToString')
- [BibleReference](#T-Aionian-BibleReference 'Aionian.BibleReference')
  - [Book](#F-Aionian-BibleReference-Book 'Aionian.BibleReference.Book')
  - [Chapter](#F-Aionian-BibleReference-Chapter 'Aionian.BibleReference.Chapter')
  - [Verse](#F-Aionian-BibleReference-Verse 'Aionian.BibleReference.Verse')
  - [CompareTo(other)](#M-Aionian-BibleReference-CompareTo-Aionian-BibleReference- 'Aionian.BibleReference.CompareTo(Aionian.BibleReference)')
  - [Equals(other)](#M-Aionian-BibleReference-Equals-Aionian-BibleReference- 'Aionian.BibleReference.Equals(Aionian.BibleReference)')
  - [Equals(obj)](#M-Aionian-BibleReference-Equals-System-Object- 'Aionian.BibleReference.Equals(System.Object)')
  - [Equals(other)](#M-Aionian-BibleReference-Equals-Aionian-BibleRegion- 'Aionian.BibleReference.Equals(Aionian.BibleRegion)')
  - [GetHashCode()](#M-Aionian-BibleReference-GetHashCode 'Aionian.BibleReference.GetHashCode')
  - [ToString()](#M-Aionian-BibleReference-ToString 'Aionian.BibleReference.ToString')
  - [op_Equality(a,b)](#M-Aionian-BibleReference-op_Equality-Aionian-BibleReference,Aionian-BibleReference- 'Aionian.BibleReference.op_Equality(Aionian.BibleReference,Aionian.BibleReference)')
  - [op_Inequality(a,b)](#M-Aionian-BibleReference-op_Inequality-Aionian-BibleReference,Aionian-BibleReference- 'Aionian.BibleReference.op_Inequality(Aionian.BibleReference,Aionian.BibleReference)')
- [BibleRegion](#T-Aionian-BibleRegion 'Aionian.BibleRegion')
  - [#ctor(start,end)](#M-Aionian-BibleRegion-#ctor-Aionian-BibleReference,Aionian-BibleReference- 'Aionian.BibleRegion.#ctor(Aionian.BibleReference,Aionian.BibleReference)')
  - [RegionEnd](#F-Aionian-BibleRegion-RegionEnd 'Aionian.BibleRegion.RegionEnd')
  - [RegionStart](#F-Aionian-BibleRegion-RegionStart 'Aionian.BibleRegion.RegionStart')
  - [Equals(other)](#M-Aionian-BibleRegion-Equals-Aionian-BibleReference- 'Aionian.BibleRegion.Equals(Aionian.BibleReference)')
  - [Equals(other)](#M-Aionian-BibleRegion-Equals-Aionian-BibleRegion- 'Aionian.BibleRegion.Equals(Aionian.BibleRegion)')
  - [Equals(obj)](#M-Aionian-BibleRegion-Equals-System-Object- 'Aionian.BibleRegion.Equals(System.Object)')
  - [GetHashCode()](#M-Aionian-BibleRegion-GetHashCode 'Aionian.BibleRegion.GetHashCode')
  - [ToString()](#M-Aionian-BibleRegion-ToString 'Aionian.BibleRegion.ToString')
  - [op_Equality(a,b)](#M-Aionian-BibleRegion-op_Equality-Aionian-BibleRegion,Aionian-BibleRegion- 'Aionian.BibleRegion.op_Equality(Aionian.BibleRegion,Aionian.BibleRegion)')
  - [op_Equality(a,b)](#M-Aionian-BibleRegion-op_Equality-Aionian-BibleRegion,Aionian-BibleReference- 'Aionian.BibleRegion.op_Equality(Aionian.BibleRegion,Aionian.BibleReference)')
  - [op_Equality(a,b)](#M-Aionian-BibleRegion-op_Equality-Aionian-BibleReference,Aionian-BibleRegion- 'Aionian.BibleRegion.op_Equality(Aionian.BibleReference,Aionian.BibleRegion)')
  - [op_Inequality(a,b)](#M-Aionian-BibleRegion-op_Inequality-Aionian-BibleRegion,Aionian-BibleRegion- 'Aionian.BibleRegion.op_Inequality(Aionian.BibleRegion,Aionian.BibleRegion)')
  - [op_Inequality(a,b)](#M-Aionian-BibleRegion-op_Inequality-Aionian-BibleRegion,Aionian-BibleReference- 'Aionian.BibleRegion.op_Inequality(Aionian.BibleRegion,Aionian.BibleReference)')
  - [op_Inequality(a,b)](#M-Aionian-BibleRegion-op_Inequality-Aionian-BibleReference,Aionian-BibleRegion- 'Aionian.BibleRegion.op_Inequality(Aionian.BibleReference,Aionian.BibleRegion)')
- [Book](#T-Aionian-Book 'Aionian.Book')
  - [#ctor()](#M-Aionian-Book-#ctor-System-Byte,System-Collections-Generic-Dictionary{System-Byte,System-Collections-Generic-Dictionary{System-Byte,System-String}},System-String- 'Aionian.Book.#ctor(System.Byte,System.Collections.Generic.Dictionary{System.Byte,System.Collections.Generic.Dictionary{System.Byte,System.String}},System.String)')
  - [BookIndex](#F-Aionian-Book-BookIndex 'Aionian.Book.BookIndex')
  - [Chapter](#F-Aionian-Book-Chapter 'Aionian.Book.Chapter')
  - [RegionalBookName](#F-Aionian-Book-RegionalBookName 'Aionian.Book.RegionalBookName')
  - [BookName](#P-Aionian-Book-BookName 'Aionian.Book.BookName')
  - [CurrentBibleBook](#P-Aionian-Book-CurrentBibleBook 'Aionian.Book.CurrentBibleBook')
  - [ShortBookName](#P-Aionian-Book-ShortBookName 'Aionian.Book.ShortBookName')
- [CrossReference](#T-Aionian-CrossReference 'Aionian.CrossReference')
  - [#ctor(source,destination)](#M-Aionian-CrossReference-#ctor-Aionian-BibleReference,Aionian-BibleRegion[]- 'Aionian.CrossReference.#ctor(Aionian.BibleReference,Aionian.BibleRegion[])')
  - [Destination](#F-Aionian-CrossReference-Destination 'Aionian.CrossReference.Destination')
  - [Source](#F-Aionian-CrossReference-Source 'Aionian.CrossReference.Source')
  - [CompareTo(other)](#M-Aionian-CrossReference-CompareTo-Aionian-CrossReference- 'Aionian.CrossReference.CompareTo(Aionian.CrossReference)')
  - [Equals(other)](#M-Aionian-CrossReference-Equals-Aionian-CrossReference- 'Aionian.CrossReference.Equals(Aionian.CrossReference)')
- [CrossReferenceDatabase](#T-Aionian-CrossReferenceDatabase 'Aionian.CrossReferenceDatabase')
  - [AllCrossReferences](#F-Aionian-CrossReferenceDatabase-AllCrossReferences 'Aionian.CrossReferenceDatabase.AllCrossReferences')
  - [ReadFromFile(treshold)](#M-Aionian-CrossReferenceDatabase-ReadFromFile-System-Int32- 'Aionian.CrossReferenceDatabase.ReadFromFile(System.Int32)')

<a name='T-Aionian-Bible'></a>
## Bible `type`

##### Namespace

Aionian

##### Summary

This denotes a Bible of a specific Language and Version/Title

<a name='M-Aionian-Bible-#ctor-System-String,System-String,System-Boolean,System-Collections-Generic-Dictionary{Aionian-BibleBook,Aionian-Book}-'></a>
### #ctor(title,language,aionianEdition,books) `constructor`

##### Summary

Default constructor for the Bible type

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| title | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Title |
| language | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Language |
| aionianEdition | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Aionian-Edition bool |
| books | [System.Collections.Generic.Dictionary{Aionian.BibleBook,Aionian.Book}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.Dictionary 'System.Collections.Generic.Dictionary{Aionian.BibleBook,Aionian.Book}') | Dictionary of Bible content |

<a name='F-Aionian-Bible-AionianEdition'></a>
### AionianEdition `constants`

##### Summary

Indicates whether this Bible is Aionian or Standard edition

<a name='F-Aionian-Bible-Books'></a>
### Books `constants`

##### Summary

The Collection of books

<a name='F-Aionian-Bible-Language'></a>
### Language `constants`

##### Summary

The Language of the bible

<a name='F-Aionian-Bible-ShortBookNames'></a>
### ShortBookNames `constants`

##### Summary

Since the *.noia database identifies every book (irrespective of the bible language) with these short names, this array is used for that purpose while Extracting it.
 Contains a list of Short Names of Books. The first index is NULL so as to match the enum BibleBook index and make its value interconvertible to this array's index

 This way, we can get short name of a book as

```
 string shortname = ShortBookNames[(byte)BibleBook.Leviticus]
 
```

<a name='F-Aionian-Bible-Title'></a>
### Title `constants`

##### Summary

The Specific bible

<a name='P-Aionian-Bible-Item-Aionian-BibleBook,System-Byte,System-Byte-'></a>
### Item `property`

##### Summary

Indexer to return the verse(as a string) given any book,chapter number and verse index

<a name='P-Aionian-Bible-Item-Aionian-BibleReference-'></a>
### Item `property`

##### Summary

Indexer to return the verse(as a string) given any book,chapter number and verse index

<a name='M-Aionian-Bible-ExtractBible-System-IO-StreamReader-'></a>
### ExtractBible(stream) `method`

##### Summary

Creates a bible from the inputted stream of a Aionian bible noia Database

##### Returns

The initiated Bible from the stream is returned

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| stream | [System.IO.StreamReader](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.StreamReader 'System.IO.StreamReader') | The Stream to the *.noia Database |

<a name='T-Aionian-BibleBook'></a>
## BibleBook `type`

##### Namespace

Aionian

##### Summary

This is a value denoting all the books in the Bible. 

Start with NULL=0, so the value of each book is also it's index in Bible. 
For example Genesis=1 and it is the 1st book, Exodus=2,...and so on.


C# has the Enum class which can return the string of each value, 
as well returning the complete string array of all enum identifiers.
Thus this enum can fulfill many requirements

<a name='T-Aionian-BibleLink'></a>
## BibleLink `type`

##### Namespace

Aionian

##### Summary

Represents a single link of an Aionian Bible

<a name='M-Aionian-BibleLink-#ctor-System-String,System-String,System-String,System-Boolean-'></a>
### #ctor() `constructor`

##### Summary

Constructor for the BibleLink type

##### Parameters

This constructor has no parameters.

<a name='F-Aionian-BibleLink-AionianEdition'></a>
### AionianEdition `constants`

##### Summary

Indicates whether the bible edition is Aionian or not

<a name='F-Aionian-BibleLink-Language'></a>
### Language `constants`

##### Summary

The Language of the bible

<a name='F-Aionian-BibleLink-Title'></a>
### Title `constants`

##### Summary

The Title of the bible

<a name='F-Aionian-BibleLink-URL'></a>
### URL `constants`

##### Summary

The URL of the bible to download

<a name='M-Aionian-BibleLink-CompareTo-Aionian-BibleLink-'></a>
### CompareTo(other) `method`

##### Summary

Compares the other link with this link in terms of precedence in a sorted array

##### Returns

A value denoting the precedence

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| other | [Aionian.BibleLink](#T-Aionian-BibleLink 'Aionian.BibleLink') | The link to compare with |

<a name='M-Aionian-BibleLink-DownloadStream'></a>
### DownloadStream() `method`

##### Summary

This is an unofficial way to download the stream which can be further used to convert into the Bible Class object.
Needless to say, this is not the necessary way to download and should not be used if it does not meet
any requiements of the developer.

##### Returns

The stream of the *.noia file is returned

##### Parameters

This method has no parameters.

##### Example

```
BibleLink link = ... // obtain a link
Bible downloadedBible = Bible.ExtractBible(link.DownloadStream()); //Convert the downloaded .noia file into a Bible
```

<a name='M-Aionian-BibleLink-DownloadStreamAsync-System-Net-DownloadProgressChangedEventHandler,System-Net-DownloadDataCompletedEventHandler-'></a>
### DownloadStreamAsync(progressChanged,downloadDataCompleted) `method`

##### Summary

Preview method for downloading and keeping track of progress of download

##### Returns

Returns the FileStream of the .noia database of Bible

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| progressChanged | [System.Net.DownloadProgressChangedEventHandler](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Net.DownloadProgressChangedEventHandler 'System.Net.DownloadProgressChangedEventHandler') | The event called when the download progress is changed |
| downloadDataCompleted | [System.Net.DownloadDataCompletedEventHandler](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Net.DownloadDataCompletedEventHandler 'System.Net.DownloadDataCompletedEventHandler') | The event called when the download is completed |

<a name='M-Aionian-BibleLink-Equals-Aionian-BibleLink-'></a>
### Equals(other) `method`

##### Summary

Compares the other link with this link in terms of equality

##### Returns

returns true if equal, otherwise false

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| other | [Aionian.BibleLink](#T-Aionian-BibleLink 'Aionian.BibleLink') | The link to compare with |

<a name='M-Aionian-BibleLink-Equals-System-Object-'></a>
### Equals(obj) `method`

##### Summary

Returns the equality of objects

##### Returns

returns true if equal, otherwise false

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| obj | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | The object to compare |

<a name='M-Aionian-BibleLink-GetAllUrlsFromWebsite'></a>
### GetAllUrlsFromWebsite() `method`

##### Summary

Returns a touple of all links available for download. Needless to say, this function requres internet

##### Returns

Returs an array of every link avaialble to download in the Aionian

##### Parameters

This method has no parameters.

<a name='M-Aionian-BibleLink-GetHashCode'></a>
### GetHashCode() `method`

##### Summary

Returns Hash Code

##### Returns

Returns Hash Code

##### Parameters

This method has no parameters.

<a name='M-Aionian-BibleLink-ToString'></a>
### ToString() `method`

##### Summary

Returns the string represntation of this object

##### Returns

Returns the URL

##### Parameters

This method has no parameters.

<a name='T-Aionian-BibleReference'></a>
## BibleReference `type`

##### Namespace

Aionian

##### Summary

Denotes a single reference

<a name='F-Aionian-BibleReference-Book'></a>
### Book `constants`

##### Summary

The Book of this reference

<a name='F-Aionian-BibleReference-Chapter'></a>
### Chapter `constants`

##### Summary

The Chapter number of this reference

<a name='F-Aionian-BibleReference-Verse'></a>
### Verse `constants`

##### Summary

The Verse number of this reference

<a name='M-Aionian-BibleReference-CompareTo-Aionian-BibleReference-'></a>
### CompareTo(other) `method`

##### Summary

Denotes which of the two verses should be ahead/behind of each other

##### Returns

int value indicating the order

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| other | [Aionian.BibleReference](#T-Aionian-BibleReference 'Aionian.BibleReference') | The other reference to compare |

<a name='M-Aionian-BibleReference-Equals-Aionian-BibleReference-'></a>
### Equals(other) `method`

##### Summary

Denotes if the queried other reference is equivalent to this one

##### Returns

Boolean result indicating if both are equal

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| other | [Aionian.BibleReference](#T-Aionian-BibleReference 'Aionian.BibleReference') | The other reference to compare |

<a name='M-Aionian-BibleReference-Equals-System-Object-'></a>
### Equals(obj) `method`

##### Summary

Denotes if the queried other reference is equivalent to this one

##### Returns

Boolean result indicating if both are equal

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| obj | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | The other reference to compare |

<a name='M-Aionian-BibleReference-Equals-Aionian-BibleRegion-'></a>
### Equals(other) `method`

##### Summary

Compares a BibleRegion to this BibleReference. It is true only if the region consists of only a single verse, which is the other BibleReference

##### Returns

boolean value indicating that both are equivalent

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| other | [Aionian.BibleRegion](#T-Aionian-BibleRegion 'Aionian.BibleRegion') | The BibleRegion to compare |

<a name='M-Aionian-BibleReference-GetHashCode'></a>
### GetHashCode() `method`

##### Summary

Returns HashCode of the object

##### Returns

The byte value of Book

##### Parameters

This method has no parameters.

<a name='M-Aionian-BibleReference-ToString'></a>
### ToString() `method`

##### Summary

Returns the string representation of the reference

##### Returns



##### Parameters

This method has no parameters.

<a name='M-Aionian-BibleReference-op_Equality-Aionian-BibleReference,Aionian-BibleReference-'></a>
### op_Equality(a,b) `method`

##### Summary

Denotes if the two refereces are equal to each other or not

##### Returns

Boolean result indicating if both are equal

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| a | [Aionian.BibleReference](#T-Aionian-BibleReference 'Aionian.BibleReference') | BibleReference operator |
| b | [Aionian.BibleReference](#T-Aionian-BibleReference 'Aionian.BibleReference') | BibleReference operator |

<a name='M-Aionian-BibleReference-op_Inequality-Aionian-BibleReference,Aionian-BibleReference-'></a>
### op_Inequality(a,b) `method`

##### Summary

Denotes if the two refereces are not equal to each other or not

##### Returns

Boolean result indicating if both are not equal

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| a | [Aionian.BibleReference](#T-Aionian-BibleReference 'Aionian.BibleReference') | BibleReference operator |
| b | [Aionian.BibleReference](#T-Aionian-BibleReference 'Aionian.BibleReference') | BibleReference operator |

<a name='T-Aionian-BibleRegion'></a>
## BibleRegion `type`

##### Namespace

Aionian

##### Summary

Denotes a continues region/range of verses

<a name='M-Aionian-BibleRegion-#ctor-Aionian-BibleReference,Aionian-BibleReference-'></a>
### #ctor(start,end) `constructor`

##### Summary

Constructor for regions

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| start | [Aionian.BibleReference](#T-Aionian-BibleReference 'Aionian.BibleReference') | The start of the region |
| end | [Aionian.BibleReference](#T-Aionian-BibleReference 'Aionian.BibleReference') | The end of the region |

<a name='F-Aionian-BibleRegion-RegionEnd'></a>
### RegionEnd `constants`

##### Summary

The reference of region end

<a name='F-Aionian-BibleRegion-RegionStart'></a>
### RegionStart `constants`

##### Summary

The reference of region start

<a name='M-Aionian-BibleRegion-Equals-Aionian-BibleReference-'></a>
### Equals(other) `method`

##### Summary

Compares a BibleReference to this region. It is true only if the region consists of only a single verse, which is the other BibleReference as parameters

##### Returns

boolean value indicating that both are equivalent

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| other | [Aionian.BibleReference](#T-Aionian-BibleReference 'Aionian.BibleReference') | The BibleReference to compare |

<a name='M-Aionian-BibleRegion-Equals-Aionian-BibleRegion-'></a>
### Equals(other) `method`

##### Summary

Compares two bible references

##### Returns

boolean value indicating both are equivalent

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| other | [Aionian.BibleRegion](#T-Aionian-BibleRegion 'Aionian.BibleRegion') | The other bible reference being checked for equality |

<a name='M-Aionian-BibleRegion-Equals-System-Object-'></a>
### Equals(obj) `method`

##### Summary

Compares object for equality

##### Returns

boolean value indicating equality

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| obj | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | object to compare |

<a name='M-Aionian-BibleRegion-GetHashCode'></a>
### GetHashCode() `method`

##### Summary

Returns the hash code of this object

##### Returns

Hash code for the object

##### Parameters

This method has no parameters.

<a name='M-Aionian-BibleRegion-ToString'></a>
### ToString() `method`

##### Summary

Denotes object as a string

##### Returns

String representation of the object

##### Parameters

This method has no parameters.

<a name='M-Aionian-BibleRegion-op_Equality-Aionian-BibleRegion,Aionian-BibleRegion-'></a>
### op_Equality(a,b) `method`

##### Summary

Compares two bible references

##### Returns

boolean value indicating equality

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| a | [Aionian.BibleRegion](#T-Aionian-BibleRegion 'Aionian.BibleRegion') | left operator |
| b | [Aionian.BibleRegion](#T-Aionian-BibleRegion 'Aionian.BibleRegion') | right operator |

<a name='M-Aionian-BibleRegion-op_Equality-Aionian-BibleRegion,Aionian-BibleReference-'></a>
### op_Equality(a,b) `method`

##### Summary

Compares a BibleReference to this region. It is true only if the region consists of only a single verse, which is the other BibleReference as parameters

##### Returns

boolean value indicating that both are equivalent

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| a | [Aionian.BibleRegion](#T-Aionian-BibleRegion 'Aionian.BibleRegion') | left operator |
| b | [Aionian.BibleReference](#T-Aionian-BibleReference 'Aionian.BibleReference') | right operator |

<a name='M-Aionian-BibleRegion-op_Equality-Aionian-BibleReference,Aionian-BibleRegion-'></a>
### op_Equality(a,b) `method`

##### Summary

Compares a BibleReference to this region. It is true only if the region consists of only a single verse, which is the other BibleReference as parameters

##### Returns

boolean value indicating that both are equivalent

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| a | [Aionian.BibleReference](#T-Aionian-BibleReference 'Aionian.BibleReference') | left operator |
| b | [Aionian.BibleRegion](#T-Aionian-BibleRegion 'Aionian.BibleRegion') | right operator |

<a name='M-Aionian-BibleRegion-op_Inequality-Aionian-BibleRegion,Aionian-BibleRegion-'></a>
### op_Inequality(a,b) `method`

##### Summary

Compares two bible references

##### Returns

boolean value indicating inequality

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| a | [Aionian.BibleRegion](#T-Aionian-BibleRegion 'Aionian.BibleRegion') | left operator |
| b | [Aionian.BibleRegion](#T-Aionian-BibleRegion 'Aionian.BibleRegion') | right operator |

<a name='M-Aionian-BibleRegion-op_Inequality-Aionian-BibleRegion,Aionian-BibleReference-'></a>
### op_Inequality(a,b) `method`

##### Summary

Compares a BibleReference to this region. It is true only if the region consists of only a single verse, which is the other BibleReference as parameters

##### Returns

boolean value indicating that both are not equivalent

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| a | [Aionian.BibleRegion](#T-Aionian-BibleRegion 'Aionian.BibleRegion') | left operator |
| b | [Aionian.BibleReference](#T-Aionian-BibleReference 'Aionian.BibleReference') | right operator |

<a name='M-Aionian-BibleRegion-op_Inequality-Aionian-BibleReference,Aionian-BibleRegion-'></a>
### op_Inequality(a,b) `method`

##### Summary

Compares a BibleReference to this region. It is true only if the region consists of only a single verse, which is the other BibleReference as parameters

##### Returns

boolean value indicating that both are not equivalent

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| a | [Aionian.BibleReference](#T-Aionian-BibleReference 'Aionian.BibleReference') | left operator |
| b | [Aionian.BibleRegion](#T-Aionian-BibleRegion 'Aionian.BibleRegion') | right operator |

<a name='T-Aionian-Book'></a>
## Book `type`

##### Namespace

Aionian

##### Summary

The Language of the bible

<a name='M-Aionian-Book-#ctor-System-Byte,System-Collections-Generic-Dictionary{System-Byte,System-Collections-Generic-Dictionary{System-Byte,System-String}},System-String-'></a>
### #ctor() `constructor`

##### Summary

The Constructor for this type

##### Parameters

This constructor has no parameters.

<a name='F-Aionian-Book-BookIndex'></a>
### BookIndex `constants`

##### Summary

The Index of the book (Starts from 1)

<a name='F-Aionian-Book-Chapter'></a>
### Chapter `constants`

##### Summary

The collection of chapters in this book

<a name='F-Aionian-Book-RegionalBookName'></a>
### RegionalBookName `constants`

##### Summary

The name of the book in the language of the region

<a name='P-Aionian-Book-BookName'></a>
### BookName `property`

##### Summary

The name of the book in English

<a name='P-Aionian-Book-CurrentBibleBook'></a>
### CurrentBibleBook `property`

##### Summary

Returns the current BibleBook enum of this chapter

<a name='P-Aionian-Book-ShortBookName'></a>
### ShortBookName `property`

##### Summary

The Short name of the book

<a name='T-Aionian-CrossReference'></a>
## CrossReference `type`

##### Namespace

Aionian

##### Summary

Denotes a single cross-reference link

<a name='M-Aionian-CrossReference-#ctor-Aionian-BibleReference,Aionian-BibleRegion[]-'></a>
### #ctor(source,destination) `constructor`

##### Summary

The constructor for CrossReference type

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| source | [Aionian.BibleReference](#T-Aionian-BibleReference 'Aionian.BibleReference') | The reference queried for cross reference |
| destination | [Aionian.BibleRegion[]](#T-Aionian-BibleRegion[] 'Aionian.BibleRegion[]') | All regions of cross references linked to the source |

<a name='F-Aionian-CrossReference-Destination'></a>
### Destination `constants`

##### Summary

The cross-references of the queried reference

<a name='F-Aionian-CrossReference-Source'></a>
### Source `constants`

##### Summary

The reference to view cross-references of

<a name='M-Aionian-CrossReference-CompareTo-Aionian-CrossReference-'></a>
### CompareTo(other) `method`

##### Summary

Compares two Cross-references

##### Returns

int value indicating order

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| other | [Aionian.CrossReference](#T-Aionian-CrossReference 'Aionian.CrossReference') | The other cross-reference to compare |

<a name='M-Aionian-CrossReference-Equals-Aionian-CrossReference-'></a>
### Equals(other) `method`

##### Summary

Compares two Cross-references

##### Returns

boolean value indicating equality

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| other | [Aionian.CrossReference](#T-Aionian-CrossReference 'Aionian.CrossReference') | The other cross-reference to compare |

<a name='T-Aionian-CrossReferenceDatabase'></a>
## CrossReferenceDatabase `type`

##### Namespace

Aionian

##### Summary

The database of all the cross-references in a bible, taken from OpenBible.info

<a name='F-Aionian-CrossReferenceDatabase-AllCrossReferences'></a>
### AllCrossReferences `constants`

##### Summary

Contains all crossreference as a Dictionary

<a name='M-Aionian-CrossReferenceDatabase-ReadFromFile-System-Int32-'></a>
### ReadFromFile(treshold) `method`

##### Summary

Reads text file containing all CRs

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| treshold | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The minimum number of votes to be considered added in list |
