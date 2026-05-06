![](cover.jpeg)

Pro ADO.NET Data

Services

Working with RESTful Data

John Shaw and Simon Evans

**Pro ADO.NET Data Services: Working with RESTful Data** **Copyright © 2009 by John Shaw and Simon Evans**

All rights reserved. No part of this work may be reproduced or transmitted in any form or by any means, electronic or mechanical, including photocopying, recording, or by any information storage or retrieval system, without the prior written permission of the copyright owner and the publisher.

ISBN-13 (pbk): 978-1-4302-1614-8

ISBN-13 (electronic): 978-1-4302-1615-5

Printed and bound in the United States of America 9 8 7 6 5 4 3 2 1

Trademarked names may appear in this book. Rather than use a trademark symbol with every occurrence of a trademarked name, we use the names only in an editorial fashion and to the benefit of the trademark owner, with no intention of infringement of the trademark.

Lead Editor: Tony Campbell

Technical Reviewer: Damien Foggon

Editorial Board: Clay Andres, Steve Anglin, Mark Beckner, Ewan Buckingham, Tony Campbell, Gary Cornell, Jonathan Gennick, Michelle Lowman, Matthew Moodie, Duncan Parkes, Jeffrey Pepper, Frank Pohlmann, Ben Renow-Clarke, Dominic Shakeshaft, Matt Wade, Tom Welsh Project Manager: Sofia Marchant

Copy Editors: Ami Knox, Heather Lang

Associate Production Director: Kari Brooks-Copony

Production Editor: Laura Cheu

Compositor: Kinetic Publishing Services, LLC

Proofreader: Nancy Bell

Indexer: Broccoli Information Management

Artist: Kinetic Publishing Services, LLC

Cover Designer: Kurt Krames

Manufacturing Director: Tom Debolski

Distributed to the book trade worldwide by Springer-Verlag New York, Inc., 233 Spring Street, 6th Floor, New York, NY 10013\. Phone 1-800-SPRINGER, fax 201-348-4505, e-mail knàno)ju<olnejcan)o^i*_ki, or visit dppl6++sss*olnejcankjheja*_ki.

For information on translations, please contact Apress directly at 2855 Telegraph Avenue, Suite 600, Berkeley, CA 94705\. Phone 510-549-5930, fax 510-549-5939, e-mail ejbk<]lnaoo*_ki, or visit dppl6++sss*

]lnaoo*_ki.

Apress and friends of ED books may be purchased in bulk for academic, corporate, or promotional use.

eBook versions and licenses are also available for most titles. For more information, reference our Special Bulk Sales–eBook Licensing web page at dppl6++sss*]lnaoo*_ki+ejbk+^qhgo]hao.

The information in this book is distributed on an “as is” basis, without warranty. Although every precau-tion has been taken in the preparation of this work, neither the author(s) nor Apress shall have any liability to any person or entity with respect to any loss or damage caused or alleged to be caused directly or indirectly by the information contained in this work.

The source code for this book is available to readers at dppl6++sss*]lnaoo*_ki.

PART 1 N N N **ADO.NET Data Service Fundamentals**

**CHAPTER 1**

**The Foundations of ADO.NET Data Services** . . . . . . . . . . . . . . . . 3

The Concept of Set- Based Logic . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 3

The Concept of Object Orientation . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 4

The Concept of Service Orientation . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 5

RESTful Thinking . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 5

The ABCs of Windows Communication Foundation . . . . . . . . . . . . . . . . . . . . 6

Addresses . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 7

Bindings . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 8

Contracts . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 10

Endpoint = Address + Binding + Contract . . . . . . . . . . . . . . . . . . . . . 11

Hosting Endpoints . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 11

Don’t Forget the Client . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 12

Putting It All Together . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 12

Standing on the Shoulders of Giants . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 13

The Universal Service Contract . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 13

Atom and JSON . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 14

Data Service Hosting . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 18

Data Service Clients. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 18

Putting It All Together . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 18

Reports of My Death Have Been Greatly Exaggerated . . . . . . . . . . . . . . . . 19

LINQ to Something . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 21

Defining LINQ . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 21

LINQ to Local Data . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 22

LINQ to Remote Data . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 23

Summary . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 24

**CHAPTER 2**

**Addressing RESTful ADO.NET Data Services** . . . . . . . . . . . . . . 25

Brief History of the Web Service . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 26

HTTP Verb Usage . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 27

Scoping Information. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 28

What Makes a Service RESTful? . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 29

HTTP Method . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 30

Resources . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 30

Addressability . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 30

Relationships . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 30

Statelessness . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 30

Getting Started: Setting Up the Environment . . . . . . . . . . . . . . . . . . . . . . . . 31

Visual Studio 2008 Components . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 31

Development Approach . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 32

Trying the New Data Service . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 40

Addressing Data . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 46

Entities (Resources) . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 48

Entity Keys (Resource Keys) . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 50

Entity Associations (Resource Navigations) . . . . . . . . . . . . . . . . . . . . . 51

Service Description . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 52

Data Representations . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 54

Formulating Queries . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 55

Sorting Data . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 56

Page Operations . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 56

Expanding Related Data . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 57

Filtering . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 61

Hosting Data Services . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 64

Surfacing Custom Data Sources Using CLR Classes . . . . . . . . . . . . . . . . . . 67

Summary . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 70

**CHAPTER 3**

**ADO.NET Data Services Development** . . . . . . . . . . . . . . . . . . . . . . 71

ADO.NET Data Services Assemblies . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 72

Debugging Data Services Using Fiddler . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 75

Client Support . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 80

DataServiceContext . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 81

DataServiceQuery . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 82

Creating Local Client Types . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 83

Language Integrated Query Support . . . . . . . . . . . . . . . . . . . . . . . . . . . 88

Creating, Updating, and Deleting Data (CUD Operations) . . . . . . . . . 90

Entity Associations . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 92

Merging Entities . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 93

Lazy Loading . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 93

Asynchronous Actions . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 94

Try Before You Buy . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 96

More Data Services Features . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 96

Scalar Values . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 97

Data Interceptors . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 99

Query Interceptors . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 99

Change Interceptors . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 100

Service Operations . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 101

Batching . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 103

Implementing Concurrency . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 106

Securing Services . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 111

Inheritance of Host Authentication . . . . . . . . . . . . . . . . . . . . . . . . . . . 111

Resource Visibility . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 112

Intercepting Data . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 114

Service Operations . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 114

Error Handling Support . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 115

Handled Exception . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 115

Unhandled Exception . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 116

HTTP Status Code Mapping . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 118

Summary . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 118

PART 2 N N N **ADO.NET Data Services in the**

**Real World**

**CHAPTER 4**

**Exposing Existing WCF SOAP Services and .NET APIs**

**Through ADO.NET Data Services** . . . . . . . . . . . . . . . . . . . . . . . . . . 121

The Legacy Customer Service . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 122

Drivers for REST Support in the Customer Service . . . . . . . . . . . . . . . . . . 128

Refactoring the Customer Service for ADO.NET Data Services . . . 128

Adding an ADO.NET Data Service Endpoint to the

Refactored Service . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 135

Implementing Write Operations in the Customer Data Service . . . 141

Summary . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 151

PART 3 N N N **ADO.NET Data Services from** **the Outside**

**CHAPTER 5**

**ASP.NET and AJAX Solutions** . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 155

The Evolution of Web Applications . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 155

The ASP.NET Server- Side Model . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 157

Commonly Used ASP.NET Controls . . . . . . . . . . . . . . . . . . . . . . . . . . . 158

Forms and Postbacks . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 159

State Management . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 159

The Page Life Cycle . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 160

Data Binding . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 161

Partial Postbacks with the Update Panel . . . . . . . . . . . . . . . . . . . . . . 162

Putting It All Together . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 163

Using ADO.NET Data Services with ASP.NET Server Side . . . . . . . 163

ASP.NET Security . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 175

Authentication . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 175

Authorization . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 175

Authentication and Authorization in ADO.NET Data Services . . . . . 176

The ASP.NET AJAX Client- Side Model . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 176

Common AJAX Library Namespaces . . . . . . . . . . . . . . . . . . . . . . . . . 177

Introducing the Script Manager . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 178

The Importance of Retail Mode . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 178

Calling ADO.NET Data Services Using the Microsoft

AJAX Library . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 179

Binding Data . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 180

Public and Private Services . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 187

Mixing ASP.NET Client and Server Models . . . . . . . . . . . . . . . . . . . . . . . . . 192

Summary . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 192

**CHAPTER 6**

**Mashing Up Data Services** . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 195

Let’s Do the Mash . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 195

Sources of Mashups . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 197

Intersecting Data . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 198

Mashup Environments . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 198

Using Microsoft Popfly . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 202

Blocks . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 202

Mashup Design Surface . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 204

Web Page Creation . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 204

Sharing Mashups . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 205

Block Development . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 206

XML Definition Files . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 208

JavaScript Class Definition . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 211

Handling Errors . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 214

Developing Popfly Blocks with Data Services . . . . . . . . . . . . . . . . . . . . . . . 214

Data Retrieval Methods . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 214

Creating a Data Services Block . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 215

Creating a Restaurant Rating Mashup . . . . . . . . . . . . . . . . . . . . . . . . . . . . 217

Enterprise Mashups. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 232

Security . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 233

Data Services . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 233

SharePoint . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 233

Summary . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 233

**CHAPTER 7**

**Silverlight 2.0 Solutions** . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 235

The Web Application Spectrum . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 235

Light Up the Web . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 236

Silverlight Controls . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 237

Layout Controls . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 239

Input Controls . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 239

Shape Controls . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 240

Data Binding . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 240

Binding Single Object Properties . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 240

Binding to Collections . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 241

Consuming Services . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 242

Consuming SOAP Services . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 242

Consuming ADO.NET Data Services . . . . . . . . . . . . . . . . . . . . . . . . . . 243

Consuming Other REST and POX Services . . . . . . . . . . . . . . . . . . . . 244

Handling Cross- Domain Requests . . . . . . . . . . . . . . . . . . . . . . . . . . . 245

Web Page Interoperability . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 246

Accessing the HTML DOM from Managed Code . . . . . . . . . . . . . . . . 246

Accessing Silverlight Managed Code from JavaScript . . . . . . . . . . 247

Debugging Silverlight Code . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 248

Summary . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 256

**CHAPTER 8**

**Using ADO.NET Data Services with BizTalk** . . . . . . . . . . . . . . 257

Why BizTalk? . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 257

Publish-and-Subscribe Architecture . . . . . . . . . . . . . . . . . . . . . . . . . . 259

Message Standards . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 261

Transformations (Mapping) . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 261

Pipelines . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 262

Orchestrations . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 262

Adapters . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 263

Configuring Your Environment . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 264

BizTalk 2006 R2 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 264

BizTalk 2009 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 266

BizTalk and ADO.NET Data Services . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 266

Review List of BizTalk Adapters . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 266

Configuring the WCF- Custom Adapter . . . . . . . . . . . . . . . . . . . . . . . . 270

Summary . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 282

PART 4 N N N **The Future of ADO.NET Data**

**Services**

**CHAPTER 9 Conclusion** . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 287

Where Are We? . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 287

Cloud Computing . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 288

Benefits of Cloud Computing . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 288

Drawbacks of Cloud Computing . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 289

Main Players . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 290

Where Does ADO.NET Data Services Fit In? . . . . . . . . . . . . . . . . . . . 295

One for the Road . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 296

SQL Server Data Services . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 297

Oslo . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 299

Entity Framework V2.0 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 300

Astoria vNext . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 301

Enriched Data Source Plug- in to Support High Scale Needs . . . . . 301

Friendly Feeds . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 302

Offline ADO.NET Data Services . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 303

Alignment with SQL Server Data Services . . . . . . . . . . . . . . . . . . . . . 303

ASP.NET DataServiceDataSource Server Control . . . . . . . . . . . . . . . 304

Summary . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 304

**INDEX** . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 305

P A R T 1

ADO.NET Data Service

Fundamentals

**What does the word “elegant” mean to you? According to one dictionary, it is defined** **as “gracefully concise and simple; admirably succinct.” Elegant is great way to describe** **ADO.NET Data Services and the underlying concepts of REST.**

**Paradoxically, ADO.NET Data Services is big on concepts and fuses together many technologies in the Microsoft stack. Therefore, let us not confuse elegance with simplicity;** **developing a data service is a hugely productive yet deceptively complex undertaking that** **requires no less consideration than developing any other kind of service.**

**The elegance of ADO.NET Data Services is demonstrated by the fact that the core technology stack is covered in a single part of the book over three chapters. These chapters take** **you on a journey through the big concepts that have shaped ADO.NET Data Services as a** **technology, and describe the fundamental knowledge you need to get working with developing and testing your own data services.**

C H A P T E R 1

The Foundations of ADO.NET

Data Services

**S**oftware development is hard; one year in development is equivalent to a dog year’s worth of change. The problem of rapid change is exacerbated by those in the industry who inces-santly call the latest innovation the silver bullet that will solve the world’s ills. While this is never the case, innovations in technology, if used appropriately, do deliver better solutions that improve the bottom line of the businesses we serve.

Underpinning technology innovations are concepts, which evolve at a much slower rate than the specifics of a new technology. Concepts help us solve many of the requirements that are common to most of the solutions that we as software developers have to deliver in the enterprise.

ADO.NET Data Services is a new technology designed to meet one of the most common requirements in software development: access to data over a network. Developers use three key concepts to meet this requirement, each of which we’ll discuss in this chapter: s 4HECONCEPTOF **set- based logic** to access data from a data source s 4HECONCEPTOF**object orientation** to apply business logic to data s 4HECONCEPTOF**service orientation** to communicate data using messages across a network

This chapter will describe the key Microsoft technologies that apply to using these concepts and explore how ADO.NET Data Services builds on top of these foundations to make working with data over a network more productive than ever before.

**The Concept of Set- Based Logic**

Set-based logic is about solving a problem in terms of sets of data, where a set of data is defined by statements that limit, group, and order the data in the set. For example, you may wish to retrieve a set of customers where the customers’ first names equal “Joe” and order the set of customers by their last names. When developers think of set- based logic, they normally think of Structured Query Language (SQL), which is the most common way of implementing set- based logic. A limitation of SQL as a technology is that it is only used to retrieve data from a data source (usually a relational database) such as SQL Server. To give developers a way to carry out set- based operations in code, Microsoft introduced Language Integrated Query (LINQ) in .NET 3.5, which **3**

![Image 1](index-11_1.jpg)

**4**

C H A P T E R 1 N T H E F O U N D A T I O N S O F A D O . N E T D A T A S E R V I C E S

applies the concept of set- based logic to work with all forms of data, whether the information comes from SQL Server or XML, or is in memory.

Under the covers, LINQ uses technologies such as SQL to work with data from the data source, but it abstracts the need for developers to learn several technologies when they have to perform set- based logic. Flavors of LINQ include LINQ to Objects, LINQ to SQL, and LINQ to XML.

**The Concept of Object Orientation**

Whereas set- based logic is used to access data, object orientation is used to provide a representation of that data to some real- world entities (objects). The reason that object orientation is so important to writing maintainable solutions is that the representation of data as it is stored in a database does not describe the behavior of that information. For example, you could have customers modeled in a ?qopkian table in SQL Server, each with a customer type, such as buyer and vendor. Clearly, some ways in which you need to interact with buyers and vendors will be the same, as they are both customers; but in other ways, the business rules you use with buyers may well differ from those customers who are vendors. For example, you may want to provide vendors with access to sales on your web site, but this information must be withheld from buyers because it is sensitive information. Yet both buyers and vendors would need to log in to the web site, so business rules dealing with authentication and authorization would need to apply to all customers.

Object orientation allows both buyer and vendor entities to inherit from a base customer entity, meaning that they can both behave as customers, but also extend this common behavior with buyer- or vendor- specific properties and methods. Figure 1-1 shows this principle, with the >quan and Raj`kn classes inheriting from the ?qopkian abstract class. The >quan and Raj`kn classes extend the base class, each adding a property and method associated with how buyers and vendors handle products. Without object orientation, it would not be possible to treat both the >quan and Raj`kn objects as customers.

**Figure 1-1.** *Simple example of the object- oriented principle of inheritance* In moving between data as it is structured in a relational database and entities, there is clearly a need to map the data between its representation in a table and its representation in an entity. This difference in structure is sometimes referred to as an **impedance mismatch**.

Traditionally, this problem would have been solved by writing mapping code in the data access layer, but recent innovations have led to the use of object relational mappers to perform the mapping between databases and objects. By using object relational mapping, the

C H A P T E R 1 N T H E F O U N D A T I O N S O F A D O . N E T D A T A S E R V I C E S

**5**

developer does not need to write tedious code to achieve this aim. Several object relational mappers are available to .NET developers, such as NHibernate, but this book will focus on Microsoft’s own ADO.NET Entity Framework, because of its close relationship with ADO.NET

Data Services and LINQ, using LINQ to Entities.

**The Concept of Service Orientation**

With set- based logic helping us access data and object orientation helping us implement business logic on that data, the final problem that needs to be solved in order to meet the original requirement is moving this data across a network. The concept of service orientation deals with this requirement by communicating data in discrete messages between a sender and a receiver application. The sender is commonly called the **client** or **proxy** and the receiver is the **service**.

The sent messages must conform to a contract dictated by the service. The contract defines exactly what structure of data is accepted by the service and how the data can be used. The format (such as XML) and encoding (such as text) of the message may differ, and the low- level protocol (transport) used for communication may differ also; however, by considering communication of data as encoded messages being sent and received over a transport using a set contract, service orientation loosely couples the sender and receiver, and acknowledges that the technology implementation of the transport and encoding may change over time. Indeed, we may also want to use different transports and encodings for different clients. For example, we may want to expose a service to external customers over the Internet using the Hypertext Transfer Protocol (HTTP) transport with a text encoding, but internally we may want to communicate using TCP/IP and a binary encoding, because internally we have control of the development of our own clients and the security of our network.

In .NET, the concept of service orientation is delivered using Windows Communication Foundation (WCF), and ADO.NET Data Services is built on top of this foundation. WCF is described in detail later on in this chapter in the section “The ABCs of Windows Communication Foundation.”

**RESTful Thinking**

If you have designed components or services in the past, you are most likely to have developed an interface or service contract, where you define what operations a component is allowed to perform. For example, you might design a contract that contains three operations: CapLnk`q_p>uÈ( LanoeopLnk`q_p, and @ahapaLnk`q_p. Each of these operations deals with a product entity and defines what you can do with a product. In other words, each operation is a **verb**, and it deals with the product entity, which is a **noun**.

Why do we write service contracts containing operations describing what a client can do with the service? It is because there is commonly no other mechanism for understanding how a service can be consumed. But the majority of **web** services use HTTP as their transport.

This protocol specifies HTTP verbs that must be sent in the request message. Therefore, if we are only exposing our service over HTTP, it is possible to use the protocol itself to understand the intent. This is the architecture proposed by Roy Fielding when he first described a style of service- oriented architecture (SOA) known as representational state transfer (REST).

**6**

C H A P T E R 1 N T H E F O U N D A T I O N S O F A D O . N E T D A T A S E R V I C E S

REST services do not require you to design your own service contracts, because you can rely on HTTP verbs to describe intent. This radically simplifies your service’s design. HTTP defines the verbs GET, PUT, POST, and DELETE. By using these built- in verbs, REST services provide access to resources (our nouns) via a Uniform Resource Indicator (URI) and an HTTP verb. For example, you could get a product by its ID by specifying dppl6++iuoanre_a*_ki+Lnk`q_po$-%

using an HTTP GET verb.

By focusing on resources rather than intent, REST services expose a behavior that is unique to this style of SOA; every resource exposed by a service is accessible to the client if the client decides to address it. This open architecture for services is much more akin to how the world uses the Internet as a whole: a pool of resources where consumers decide what they want to access.

**The ABCs of Windows Communication Foundation**

Anyone who has built software on any scale is likely to have had to work with APIs that deal with communicating information between two or more computers. All forms of communication involve creating messages that are transported over the wire from one computer to another. If you look at this concept from a far enough distance, all applications have similar communication requirements, and yet up until recently developers have had to learn different APIs for different forms of communication. For example, a developer using .NET 1.1 would use ASMX

web services (Ouopai*Sa^*Oanre_ao) for communication over HTTP using SOAP messages, the Ouopai*Iaoo]cejc namespace for communications over TCP/IP or RPC using MSMQ messages, and remoting (Ouopai*Naikpejc) for communications over TCP/IP using binary messages to remoting applications.

While this proliferation of APIs makes the developer’s life much harder, meaning they have to learn and relearn a list of APIs that keeps growing as the communication protocols evolve, it has a more damaging impact on the investment made by the owner of your software; as your business changes, the requirements you have of your software inevitably change, which can include changing how your solutions need to communicate with other solutions. This inevitably means switching communication APIs and throwing away much of your existing investment. Furthermore, if you want to extend your application to support more than one form of communication, you will have to duplicate effort in your architecture by supporting more than one API.

In.NET 3.0, Microsoft introduced WCF to provide a universal API for communications to and from the Windows platform. This rich framework is able to serve as such an API because it abstracts all the common behaviors that communication protocols share into its architecture, and provides extensibility points to accommodate future changes and additions to communication protocols.

You may well be wondering why such an undertaking has not been conducted before.

While the concept of communications via messages is simple to grasp, the intricate differences between each communication protocol make the job of abstraction a monumental task. WCF

was over two years in the making before the first version was released. When this work was started back in 2003, many in the industry thought that all web services would adopt SOAP

over HTTP as the standard communications protocol for web services.

C H A P T E R 1 N T H E F O U N D A T I O N S O F A D O . N E T D A T A S E R V I C E S

**7**

**WHAT IS SOAP?**

SOAP, which stands for Simple Object Access Protocol, is a W3C messaging specification based on XML.

The specification defines three major parts to a message structure: the envelope, the header, and the body.

The SOAP header and the body are both contained within the envelope, which is the root element of a SOAP message. The header contains important metadata that relates to how the message should be used by a service. For example, one common header is the Action header used to address a SOAP message. The body contains the core information that is consumed by a service.

However, in recent years, REST has become more ubiquitous than SOAP as a standard for public services available across the Internet. Fortunately, the WCF team’s investment in abstracting the concepts of communication paid dividends, as they were easily able to accommodate the communication requirements of REST in .NET 3.5.

WCF abstracts the communication of messages into three key pillars: address, binding, and contract (ABC). An **address** identifies **who** the intended recipient for the message is. In the Internet world, this is most commonly a URI, but in other communication protocols, the address may take on other forms. A **binding** describes **how** the message will be communicated, including which transport and encoding to use, as well as any other policies such as security that apply to how the message is communicated. For example, a SOAP- formatted message may be sent over an HTTP transport using text encoding. A **contract** describes **what** format the message(s) will take, what a service can do, and what format any faults in the service will take.

**Addresses**

For anyone who uses the Internet, the concept of an address is most easily associated with entering a Uniform Resource Locator (URL) into a browser to retrieve a web page. The URL

points to the location of a resource on the Internet. The URL is a subset of a URI, which defines both the location and the Uniform Resource Name (URN) for the resource. This URI is the address of the web page, which is coupled to the transport you are using (HTTP). REST

services such as those you develop using ADO.NET Data Services are entirely reliant on the addressing capabilities of HTTP; once you strip away the semantics of a message sent using HTTP, the content of the message does not include the address of the intended recipient.

While addressing for REST services is a simple matter of understanding that the URI is the address, it is worth understanding the importance of addressing within the broader sphere of messaging architectures and message topologies. REST- based services are broadly used by consumers that adopt a request- reply message exchange pattern; this means the client (such as a browser) sends a request message to a URI address and waits for a response from that URI. However, other important message exchange patterns exist, such as one- way (datagram) messaging, where the client sends a message without waiting for a reply. One- way messaging is an important pattern because it allows high- scale messaging for circumstances where the client need not wait for a response from the service.

A message topology often used with one- way messaging is a **service intermediary**. Consider a service intermediary to be a similar concept to a postman, who delivers your mail without knowing or caring about the content. For example, a service intermediary may be used to take a text- encoded message sent via HTTP over the Internet and forward the message on using

**8**

C H A P T E R 1 N T H E F O U N D A T I O N S O F A D O . N E T D A T A S E R V I C E S

binary encoding over TCP/IP. Service intermediaries are only concerned with whom the recipient of the message is, and thus they must understand the address of the message. Because REST

services rely on the URI for addressing, it is assumed that this URI is the ultimate recipient of the message, because the message does not contain any other address. Therefore, intermediaries cannot be easily employed using solely REST- based architectures.

N**Note** Another important message topology that relies heavily on the concept of addressing is the **service** **broker topology**, where the broker acts as a hub to messages published to it and then broadcasts messages to subscribers of the published message. An important example of a service broker is BizTalk Server.

**Bindings**

In WCF a binding describes how messages are sent and received. The binding is used to create a **channel stack**, where each channel in the stack is a facet of the overall method of communication. A channel stack must always include an encoding and a transport (such as text sent over HTTP), but it can also include other information, such as security or WS- * policies as described by the binding.

**WHAT IS WS- *?**

WS-* is a set of standardized web service policies for SOAP- based messages. The policies have a number of contributors including Microsoft, IBM, and Sun Microsystems, which ensure their adoption across platforms.

WS-* policies handle common messaging requirements that are not standardized by the SOAP protocol itself. Such policies include WS- Addressing, which standardizes the method used to address a message, WS- Security, which applies message- level security, and WS- ReliableMessaging, which can be used to guarantee message ordering between sender and receiver.

In WCF you can create a binding from scratch, but several commonly used bindings come out the box, including Sa^Dppl>ejèjc (since .NET 3.5), which is used by ADO.NET Data Services to describe how RESTful messages are sent and received. Bindings can be configured either in code or, more commonly, within a configuration file. Listing 1-1 shows example bindings for both a Sa^Dppl>ejèjc (used for REST services) and SoDppl>ejèjc (used by SOAP

services that use WS- * policies).

**Listing 1-1.** *Example WCF Configurations for a REST and WS- * Service* 8_kjbecqn]pekj:

8ouopai*oanre_aIkàh:

8^ejèjco:

8soDppl>ejèjc:

8^ejèjcj]ia9O]ilhaSoDppl>ejèjc:

8nahe]^haOaooekjaj]^hà9pnqa+:

C H A P T E R 1 N T H E F O U N D A T I O N S O F A D O . N E T D A T A S E R V I C E S

**9**

8oa_qnepuikà9Jkja:

8iaoo]ca_heajp?naàjpe]hPula9Jkjajackpe]paOanre_a?naàjpe]h9b]hoa aop]^heodOa_qnepu?kjpatp9b]hoa+:

8+oa_qnepu:

8+^ejèjc:

8+soDppl>ejèjc:

8+^ejèjco:

8oanre_ao:

8oanre_a^ad]rekn?kjbecqn]pekj9=lnaoo*Oanre_ao*O]ilhaSa^Oanre_a>ad]rekn j]ia9=lnaoo*Oanre_ao*O]ilhaSa^Oanre_a:

8aj`lkejp^ad]rekn?kjbecqn]pekj9=lnaoo*Oanre_ao*O]ilhaSa^Aj`lkejp>ad]rekn

^ejèjc9sa^Dppl>ejèjcj]ia9Sa^Aj`lkejp

^ejèjcJ]iaol]_a9dppl6++o_dai]o*]lnaoo*_ki+

_kjpn]_p9=lnaoo*Oanre_ao*EO]ilhaSa^Oanre_a+:

8+oanre_a:

8oanre_a^ad]rekn?kjbecqn]pekj9=lnaoo*Oanre_ao*O]ilhaSoOanre_a>ad]rekn j]ia9=lnaoo*Oanre_ao*O]ilhaSoOanre_a:

8aj`lkejp^ejèjc9soDppl>ejèjc^ejèjc?kjbecqn]pekj9O]ilhaSoDppl>ejèjc j]ia9SoAj`lkejp_kjpn]_p9=lnaoo*Oanre_ao*EO]ilhaSoOanre_a+: 8dkop:

8^]oa=``naooao:

8]``^]oa=``naoo9dppl6++hk_]hdkop+O]ilhaSoOanre_a+:

8+^]oa=``naooao:

8+dkop:

8+oanre_a:

8+oanre_ao:

8oanre_aDkopejcAjrenkjiajp]olJap?kil]pe^ehepuAj]^hà9pnqa+: 8^ad]rekno:

8aj`lkejp>ad]rekno:

8^ad]reknj]ia9=lnaoo*Oanre_ao*O]ilhaSa^Aj`lkejp>ad]rekn: 8aj]^haSa^O_nelp+:

8+^ad]rekn:

8+aj`lkejp>ad]rekno:

8oanre_a>ad]rekno:

8^ad]reknj]ia9=lnaoo*Oanre_ao*O]ilhaSa^Oanre_a>ad]rekn: 8oanre_aIap]`]p]dpplCapAj]^hà9pnqa+:

8oanre_a@a^qcej_hqàAt_alpekj@ap]ehEjB]qhpo9pnqa+:

8+^ad]rekn:

8^ad]reknj]ia9=lnaoo*Oanre_ao*O]ilhaSoOanre_a>ad]rekn: 8oanre_aIap]`]p]dpplCapAj]^hà9pnqa+:

8oanre_aOa_qnepu=qèp]qèpHkcHk_]pekj9=llhe_]pekj+:

8+^ad]rekn:

8+oanre_a>ad]rekno:

8+^ad]rekno:

8+ouopai*oanre_aIkàh:

8+_kjbecqn]pekj:

**10**

C H A P T E R 1 N T H E F O U N D A T I O N S O F A D O . N E T D A T A S E R V I C E S

Sa^Dppl>ejèjc defines a channel stack with HTTP/HTTPS as its transport and text as its encoding. It differs from other HTTP- based bindings such as >]oe_Dppl>ejèjc in that it does not assume the semantics of a SOAP message. Therefore, it does not wrap the contents of the message inside an envelope, and it does not set the address of the message using a URI defined in an action header. Instead, it relies on the URI used by the HTTP protocol itself to address the message.

An encoding is a core part of all channel stacks created by WCF for any binding. It is important to understand that an encoding is not the same concept as serialization. **Serialization** is the process of taking an in- memory object and writing the contents of the object into a message.

During object serialization, the serializer will format the message in a particular way, such as in XML or JSON format. Once the message has been serialized, an encoding is then required to specify how the message will be streamed over the wire. For example, an object may be serialized to XML and then encoded into a binary message sent over the wire. In the context of ADO.

NET Data Services, all data is transmitted using a text encoding and is serialized either into JSON or Atom format. This is controlled by specifying an Accept HTTP header on the request message.

**Contracts**

Contracts describe the messages that are exchanged between a client and a service. WCF

enables you to design contracts that define the types of data passed using data contracts and how this data can be used through service contracts, which contain one or more operations describing what methods a service supports. An easy way to consider service contracts is that they are the verbs that describe what a service does, and data contracts are the nouns that describe the objects passed between services.

In SOAP services, data contracts and service contracts are represented by XML Schema Definitions (XSDs) that you define. The service exposes a Web Service Definition Language (WSDL) that a client can examine to understand how to consume these contracts.

REST services differ from SOAP services in that they use the HTTP verbs and the URI to describe the service operations (what a service can do). Therefore, REST services have no need for a WSDL to describe service operations. REST services use the verbs of HTTP to describe the action of the message in terms of Create, Read, Update, and Delete (CRUD) semantics. So, for example, if you are reading data from a REST service, the message will use the HTTP GET verb along with the URI called to identify what information to read from the service. Alternatively, if you are updating data from a REST service, you will use the HTTP POST verb and post the data to the service in the request message.

When messages are received by a service’s channel stack, the message needs to be passed on to the correct service operation as defined in the service’s contract. WCF conducts this wiring job in a class called the ?d]jjah@eol]p_dan. In WCF services that use Sa^Dppl>ejèjc, the

?d]jjah@eol]p_dan handles wiring a URI and HTTP verb to a service operation in a service contract by examining the Sa^Cap (for HTTP GET) and Sa^Ejrkga (for other HTTP verbs) attributes of the operations in a service contract. WCF also provides a class named QnePailh]pa, which can be used to understand URI patterns, defining the format of arguments passed into the service operation via the URI. This is in contrast to SOAP messages that use >]oe_Dppl>ejèjc, where the ?d]jjah@eol]p_dan examines the message’s Action header to determine which service operation to execute.

C H A P T E R 1 N T H E F O U N D A T I O N S O F A D O . N E T D A T A S E R V I C E S

**11**

**Endpoint = Address + Binding + Contract**

By using the constructs of address, binding, and contract, WCF delivers a conceptual model for building systems that need to communicate using messages. These three collectively describe an endpoint for a service. A service may expose many endpoints, either because the service exposes many contracts or because the service exposes the same contract using different bindings. For example, a service may want to expose a contract using one endpoint configured to use a SoDppl>ejèjc for clients consuming the service from the Internet, and a different endpoint exposing the same contract using JapP_l>ejèjc for internal clients, where security requirements are different and internal clients are able to take advantage of binary encoding across the LAN.

N**Note** WCF comes with a configuration editor in the SDK to help you safely edit the bindings you use to expose your service endpoints.

**Hosting Endpoints**

For a service to expose one or more endpoints to clients, the service needs a host in which to control instances of each endpoint at runtime. WCF defines a Oanre_aDkop class that reads the description of the endpoint’s binding, constructs a channel stack, and opens and closes communications for the service at a given address. In WCF, a host can be any AppDomain, from a console application to a web site running in IIS. IIS is a common choice to host HTTP- based bindings, because it manages process recycling and failure. In Windows Server 2008, Windows Activation Services (WAS) provides similar hosting semantics for non-HTTP- based endpoints.

Alternatively, you can host a service outside of IIS or WAS, but you are responsible for keeping that process running and restarting the process after failure.

N**Note** During testing, it is quite common to use a console application as a host for ease of debugging, but in production, services are commonly hosted in IIS or WAS.

In addition to requiring a service host, WCF also defines a factory class called Oanre_aDkopB]_pknu, which is used by WCF in managed environments such as IIS to instantiate the Oanre_aDkop class from a declarative statement placed in a service host file (an SVC file). You can subclass both the Oanre_aDkop and Oanre_aDkopB]_pknu classes to add code specific to your hosting requirements. Data services have a predefined service host called @]p]Oanre_aDkop and a factory called @]p]Oanre_aDkopB]_pknu that together contain all the extra ADO.NET Data Services–specific wiring for hosts of data services. ADO.NET Data Services assumes that you will host your service in IIS (or Visual Studio Web Development Server), which is a fair assumption given that ADO.NET Data Services is tightly coupled to the HTTP transport. Therefore a data service is called by addressing a SVC host file.

![Image 2](index-19_1.jpg)

![Image 3](index-19_2.jpg)

![Image 4](index-19_3.jpg)

![Image 5](index-19_4.jpg)

![Image 6](index-19_5.jpg)

**12**

C H A P T E R 1 N T H E F O U N D A T I O N S O F A D O . N E T D A T A S E R V I C E S

**Don’t Forget the Client**

When considering service design, it is equally as important to consider the design of the service from the perspective of a calling client; if your service’s contracts are difficult to consume, you will dissuade developers from using your service. Regardless of how you design a service, a client needs to understand how to send and receive messages to and from a service in the correct format over the correct transport to the correct address.

Most WCF clients address this requirement by creating a set of proxy classes, which can be handwritten or generated using or_qpeh*ata (a tool that comes with the SDK). These proxy classes serialize and deserialize to the correct message format and deal with creating the correct channel stack in order to communicate with the service.

**Putting It All Together**

A summary of all the preceding discussion on WFC leaves us with a generic WCF architecture that looks the one in Figure 1-2.

System.ServiceModel.ServiceHost

WCF Channel Layer

Binding

Transport Channel

System .ServiceModel.Di spatcher.ChannelDispatcher

Encoding Channel

WCF Service Model Layer

IMySv Contra ct c

M yService Implementation

Address

Request

Message

**Figure 1-2.** *Overview of a generic WCF architecture* Understanding how WCF defines address, binding, and contract helps you to understand how ADO.NET Data Services has built on top of this foundation, and how this can fit into your broader enterprise SOA.

C H A P T E R 1 N T H E F O U N D A T I O N S O F A D O . N E T D A T A S E R V I C E S

**13**

**Standing on the Shoulders of Giants**

So what exactly is ADO.NET Data Services? It is best described as the marriage of the technologies that together meet the requirement of accessing data over a network. ADO.NET Data Services uses WCF’s ability to create REST- style services, coupled with LINQ’s ability to perform set- based logic on a data source such as the Entity Framework, which maps data between a relational database and entities.

So ADO.NET Data Services is standing on the shoulders of giants in the .NET universe.

What it adds to this already rich technology stack is simplicity. While WCF, LINQ, and the Entity Framework could be used without ADO.NET Data Services to meet our requirement, ADO.NET Data Services adds an extra layer to the architecture that simplifies the marriage of these technologies. ADO.NET Data Services makes several assumptions about exactly how the requirement of remote data access will be delivered using REST- based services that s **Only** work using HTTP/HTTPS

s **Only** work using Atom or JSON format messages using a text encoding s **Only** work using a REST- based URI structure that is dictated for you s **Only** work using operations that return the LINQ interface EMqanu]^ha On the face of it, this may seem very limiting, but in reality most of these limitations are intrinsic to REST services themselves. REST services assume that you are designing services for the Web (and are thus reliant on HTTP as the underlying protocol). While this clearly doesn’t apply to all services, it does to the vast majority, and for all other services you can still leverage WCF and build an architecture sympathetic to both needs.

Data services are composed of REST services, and these services use the URI for addressing and calling a service operation, together with a corresponding HTTP verb (such as GET).

They use Sa^Dppl>ejèjc, which defines text- encoded messages transported over HTTP or HTTPS without any form of message envelope. These services have a predefined format for how to pass arguments via a service URI (similar in concept to a prewritten QnePailh]pa).

**The Universal Service Contract**

It is well known in software development that the cost of changing code increases dramatically once a version of the software has gone into production. Although change is something that we must all embrace, we should also be aware of any reasonable measures we can take while designing a solution that will limit this cost.

The most costly aspect to developing and evolving services is undoubtedly the cost of changing contracts in production. One of the reasons for such a cost to changing contracts is that you may need to support clients that consume an older version of the contract, while you roll out your new version of the service.

With SOAP services you define what you **can** do with a service; in ADO.NET Data Services you define what you **cannot** do with a service by locking down resources you do not want a client to access and making all accessible resources queryable and addressable. The impact of this REST- based architecture on contract design is that you do not need to specify lots of service operations that define what your service does, and locking down service resources does not involve any contract changes. Thus this architecture reduces the chances of changing your

**14**

C H A P T E R 1 N T H E F O U N D A T I O N S O F A D O . N E T D A T A S E R V I C E S

service contracts, because your contracts will only be affected by changes to the resources themselves.

ADO.NET Data Services defines a service contract out of the box named ENamqaopD]j`han. This contract defines only one service operation called Lnk_aooNamqaopBknIaoo]ca and is implemented by a class called @]p]Oanre_a8P:, where P is a LINQ data source that implements EMqanu]^ha8P:.

The service operation Lnk_aooNamqaopBknIaoo]ca enables you to access any information from the underlying data source via a URI and HTTP verb. Therefore, the URI becomes programmable using set- based logic, much like SQL. You define in @]p]Oanre_a8P: what is not accessible by setting up access rules in the Ejepe]hevaOanre_a method.

**Atom and JSON**

ADO.NET Data Services serializes messages into either Atom or JSON format, depending on the Accept HTTP header in the request message. Atom is a subset of XML, which is defined by a prewritten XML schema. JSON is not XML based, but it is defined by a standard contained in RFC 4627. Both of these message formats have one thing in common, which is that every data item in a **message** contains both the data and the type of data being sent or received. This is in contrast to SOAP services, where the types are defined by a separate XML schema rather than being part of the message itself.

The impact of using either Atom or JSON for serialization is that so long as your client understands the serialization format, it will be able to understand the types of data in the message without needing to refer to a separate contract. Additionally, ADO.NET Data Services makes all related data easily addressable, by exposing URIs for any related resources not returned in the response. Listing 1-2 shows an ADO.NET Data Services raw- text response serialized into Atom format, while Listing 1-3 shows the equivalent data in JSON format.

**Listing 1-2.** *Example ADO.NET Data Service Response Using Atom format* 8;tihranoekj9-*,aj_kèjc9Ïqpb)4Ïop]j`]hkja9uao;:

8baà

tih6^]oa9dppl6++hk_]hdkop*6-034+=lnaoo*@]p]*Oanre_ao*?qopkianOanre_a*Dkop+

?qopkian@]p]Oanre_a*or_+tihjo6`9dppl6++o_dai]o*ie_nkokbp*_ki+]`k+.,,3+,4+

`]p]oanre_aotihjo6i9dppl6++o_dai]o*ie_nkokbp*_ki+]`k+.,,3+,4+

`]p]oanre_ao+iap]`]p]tihjo9dppl6++sss*s/*knc+.,,1+=pki:

8pephapula9patp:?qopkiano8+pepha:

8è:dppl6++hk_]hdkop*6-034+=lnaoo*@]p]*Oanre_ao*?qopkianOanre_a*Dkop+

?qopkian@]p]Oanre_a*or_+?qopkiano8+è:

8ql`]pà:.,,4),5),3P.,6,,60-V8+ql`]pà:

8hejgnah9oahbpepha9?qopkianodnab9?qopkiano+:

8ajpnu:

8è:dppl6++hk_]hdkop*6-034+=lnaoo*@]p]*Oanre_ao*?qopkianOanre_a*Dkop+

?qopkian@]p]Oanre_a*or_+?qopkiano$/%8+è:

8pephapula9patp:8+pepha:

8ql`]pà:.,,4),5),3P.,6,,60-V8+ql`]pà:

8]qpdkn:

8j]ia+:

8+]qpdkn:

8hejgnah9aèppepha9?qopkiandnab9?qopkiano$/%+:

C H A P T E R 1 N T H E F O U N D A T I O N S O F A D O . N E T D A T A S E R V I C E S

**15**

8hejgnah9dppl6++o_dai]o*ie_nkokbp*_ki+]`k+.,,3+,4+`]p]oanre_ao+nah]pà+Cajàn pula9]llhe_]pekj+]pki'tih7pula9ajpnupepha9Cajàndnab9?qopkiano$/%+Cajàn+: 8hejgnah9dppl6++o_dai]o*ie_nkokbp*_ki+]`k+.,,3+,4+`]p]oanre_ao+nah]pà+

O]hqp]pekjpula9]llhe_]pekj+]pki'tih7pula9ajpnupepha9O]hqp]pekj dnab9?qopkiano$/%+O]hqp]pekj+:

8hejgnah9dppl6++o_dai]o*ie_nkokbp*_ki+]`k+.,,3+,4+`]p]oanre_ao+

nah]pà+=``naoopula9]llhe_]pekj+]pki'tih7pula9baàpepha9=``naoo dnab9?qopkiano$/%+=``naoo+:

8hejg

nah9dppl6++o_dai]o*ie_nkokbp*_ki+]`k+.,,3+,4+`]p]oanre_ao+nah]pà+PahaldkjaJqi^an pula9]llhe_]pekj+]pki'tih7pula9baàpepha9PahaldkjaJqi^an

dnab9?qopkiano$/%+PahaldkjaJqi^an+:

8_]packnupani9?qopkianIkàh*?qopkian

o_daia9dppl6++o_dai]o*ie_nkokbp*_ki+]`k+.,,3+,4+`]p]oanre_ao+o_daia+: 8_kjpajppula9]llhe_]pekj+tih:

8i6lnklanpeao:

8`6?qopkianEì6pula9Aì*Ejp/.:/8+`6?qopkianÈ:

8`6BenopJ]ia:F]ja8+`6BenopJ]ia:

8`6H]opJ]ia:Oiepd8+`6H]opJ]ia:

8`6@]paKb>enpdi6pula9ÏAì*@]paPeiaÏ:-54.),/),-P,,6,,6,,8+`6@]paKb>enpd: 8+i6lnklanpeao:

8+_kjpajp:

8+ajpnu:

8ajpnu:

8è:dppl6++hk_]hdkop*6-034+=lnaoo*@]p]*Oanre_ao*?qopkianOanre_a*Dkop+

?qopkian@]p]Oanre_a*or_+?qopkiano$1%8+è:

8pephapula9patp:8+pepha:

8ql`]pà:.,,4),5),3P.,6,,60-V8+ql`]pà:

8]qpdkn:

8j]ia+:

8+]qpdkn:

8hejgnah9aèppepha9?qopkiandnab9?qopkiano$1%+:

8hejgnah9dppl6++o_dai]o*ie_nkokbp*_ki+]`k+.,,3+,4+`]p]oanre_ao+nah]pà+Cajàn pula9]llhe_]pekj+]pki'tih7pula9ajpnupepha9Cajàndnab9?qopkiano$1%+Cajàn+: 8hejgnah9dppl6++o_dai]o*ie_nkokbp*_ki+]`k+.,,3+,4+`]p]oanre_ao+nah]pà+

O]hqp]pekjpula9]llhe_]pekj+]pki'tih7pula9ajpnupepha9O]hqp]pekj dnab9?qopkiano$1%+O]hqp]pekj+:

8hejgnah9dppl6++o_dai]o*ie_nkokbp*_ki+]`k+.,,3+,4+`]p]oanre_ao+nah]pà+

=``naoopula9]llhe_]pekj+]pki'tih7pula9baàpepha9=``naoo

dnab9?qopkiano$1%+=``naoo+:

8hejgnah9dppl6++o_dai]o*ie_nkokbp*_ki+]`k+.,,3+,4+`]p]oanre_ao+nah]pà+

PahaldkjaJqi^anpula9]llhe_]pekj+]pki'tih7pula9baàpepha9PahaldkjaJqi^an dnab9?qopkiano$1%+PahaldkjaJqi^an+:

8_]packnupani9?qopkianIkàh*?qopkian

o_daia9dppl6++o_dai]o*ie_nkokbp*_ki+]`k+.,,3+,4+`]p]oanre_ao+o_daia+: 8_kjpajppula9]llhe_]pekj+tih:

8i6lnklanpeao:

**16**

C H A P T E R 1 N T H E F O U N D A T I O N S O F A D O . N E T D A T A S E R V I C E S

8`6?qopkianEì6pula9Aì*Ejp/.:18+`6?qopkianÈ:

8`6BenopJ]ia:Fkdj8+`6BenopJ]ia:

8`6H]opJ]ia:Oiepd8+`6H]opJ]ia:

8`6@]paKb>enpdi6pula9ÏAì*@]paPeiaÏ:-52/),5),5P,,6,,6,,8+`6@]paKb>enpd: 8+i6lnklanpeao:

8+_kjpajp:

8+ajpnu:

8+baà:

**Listing 1-3.** *Example ADO.NET Data Service Response Using JSON Format* w`6W

w

[[iap]`]p]6w

qne6dppl6++hk_]hdkop*6-034+=lnaoo*@]p]*Oanre_ao*?qopkianOanre_a*Dkop+

?qopkian@]p]Oanre_a*or_+?qopkiano$/%(pula6?qopkianIkàh*?qopkian y(?qopkianÈ6/(BenopJ]ia6F]ja(H]opJ]ia6Oiepd(@]paKb>enpd6

X+@]pa$/4/3444,,,,,%X+(Cajàn6w

[[àbannà6w

qne6dppl6++hk_]hdkop*6-034+=lnaoo*@]p]*Oanre_ao*?qopkianOanre_a*Dkop+

?qopkian@]p]Oanre_a*or_+?qopkiano$/%+Cajàn

y

y(O]hqp]pekj6w

[[àbannà6w

qne6dppl6++hk_]hdkop*6-034+=lnaoo*@]p]*Oanre_ao*?qopkianOanre_a*Dkop+

?qopkian@]p]Oanre_a*or_+?qopkiano$/%+O]hqp]pekj

y

y(=``naoo6w

[[àbannà6w

qne6dppl6++hk_]hdkop*6-034+=lnaoo*@]p]*Oanre_ao*?qopkianOanre_a*Dkop+

?qopkian@]p]Oanre_a*or_+?qopkiano$/%+=``naoo

y

y(PahaldkjaJqi^an6w

[[àbannà6w

qne6dppl6++hk_]hdkop*6-034+=lnaoo*@]p]*Oanre_ao*?qopkianOanre_a*Dkop+

?qopkian@]p]Oanre_a*or_+?qopkiano$/%+PahaldkjaJqi^an

y

y

y(w

[[iap]`]p]6w

qne6dppl6++hk_]hdkop*6-034+=lnaoo*@]p]*Oanre_ao*?qopkianOanre_a*Dkop+

?qopkian@]p]Oanre_a*or_+?qopkiano$1%(pula6?qopkianIkàh*?qopkian y(?qopkianÈ61(BenopJ]ia6Fkdj(H]opJ]ia6Oiepd(

C H A P T E R 1 N T H E F O U N D A T I O N S O F A D O . N E T D A T A S E R V I C E S

**17**

@]paKb>enpd6ÎX+@]pa$)-55./40,,,,,%X+Ï(Cajàn6w

[[àbannà6w

qne6dppl6++hk_]hdkop*6-034+=lnaoo*@]p]*Oanre_ao*?qopkianOanre_a*Dkop+

?qopkian@]p]Oanre_a*or_+?qopkiano$1%+Cajàn

y

y(O]hqp]pekj6w

[[àbannà6w

qne6dppl6++hk_]hdkop*6-034+=lnaoo*@]p]*Oanre_ao*?qopkianOanre_a*Dkop+

?qopkian@]p]Oanre_a*or_+?qopkiano$1%+O]hqp]pekj

y

y(=``naoo6w

[[àbannà6w

qne6dppl6++hk_]hdkop*6-034+=lnaoo*@]p]*Oanre_ao*?qopkianOanre_a*Dkop+

?qopkian@]p]Oanre_a*or_+?qopkiano$1%+=``naoo

y

y(PahaldkjaJqi^an6w

[[àbannà6w

qne6dppl6++hk_]hdkop*6-034+=lnaoo*@]p]*Oanre_ao*?qopkianOanre_a*Dkop+

?qopkian@]p]Oanre_a*or_+?qopkiano$1%+PahaldkjaJqi^an

y

y

y

Yy

A data service is able to understand the types of data from the underlying data source and emit these types within messages serialized into Atom or JSON format. This means that there is no need to develop your own data contracts as you would have done with SOAP services because the serialization format and the data source define these contracts for you.

N**Note** You should be aware however, that making changes to your underlying data source (such as the Entity Framework) will still effectively force you to version your service for customers who are still consuming the older data model.

The reason ADO.NET Data Services supports both Atom and JSON formats is that they are both useful in different circumstances. Atom- formatted messages are useful in cases where the client can work most effectively with XML (such as a Silverlight 2.0 client). The JSON format serializes messages into an object array format native to JavaScript clients (such as an HTML

web page running in a browser). Browsers are therefore able to work with JSON- formatted data more efficiently than XML- formatted data because the former can be manipulated natively in JavaScript.

**18**

C H A P T E R 1 N T H E F O U N D A T I O N S O F A D O . N E T D A T A S E R V I C E S

**Data Service Hosting**

ADO.NET Data Services assumes that your service will be hosted in IIS (or Visual Studio Web Development Server) and provide a @]p]Oanre_aDkop8P:, which supplies that additional wiring for building an ADO.NET Data Services host.

**Data Service Clients**

ADO.NET Data Services clients need to concern themselves with amending the HTTP =__alp header in their HTTP request to ensure that a response is returned using the required data format (Atom or JSON). Additionally, with REST services such as those built using ADO.NET

Data Services, it is not essential to create a set of proxy classes, because the address and transport are defined by HTTP. As most clients understand how to communicate over HTTP using a URI, it is possible to just create a simple HTTP request and parse the response. For example, you could use the Sa^?heajp class in the .NET Framework to create a simple HTTP request using HTTP GET.

Whether or not you use a set of proxy classes will depend on the type of client you are developing; a client developed for Ajax use (using JSON- formatted messages) will send a request using the browser’s XMLHTTP capabilities. In this case, communications will be instigated by JavaScript running in a browser. Frameworks such as ASP.NET AJAX simplify the consumption of data services in JavaScript by providing prebuilt JavaScript libraries that deal with issues such as those relating to browser compatibility.

If you are consuming a data service from .NET code, you can use a tool provided with the ADO.NET Data Services SDK named @]p]Or_Qpeh*ata, which generates a .NET proxy for your service. The additional benefit this proxy has over just creating an HTTP request is that it understands how to serialize and deserialize Atom, and also provides LINQ to Data Services, which enables you to query your data service as though it were any other LINQ- based data source.

**Putting It All Together**

A summary of all the discussion of how ADO.NET Data Services fits in WCF leaves us with an ADO.NET Data Services–WCF architecture that looks like Figure 1-3.

C H A P T E R 1 N T H E F O U N D A T I O N S O F A D O . N E T D A T A S E R V I C E S

**19**

System.Data.Services.DataServiceHost

WCF Channel Layer

WebHttpBinding

HTTP Transport

System.ServiceModel.Dispatcher.ChannelDispatcher

Channel

Text Encoding

Channel

)

WCF Service Model Layer

IRequestHandler

System.Data.Services.DataService<MyObjectContext>

LINQ Query

ADO.NET Entity Framework

MyObjectContext

http://mysite.com/myservice/Products(1

IQueryable<T>

System.Data.Objects.ObjectQuery<T>

SQL

Database

HTTP

Request

**Figure 1-3.** *Overview of the ADO.NET Data Services architecture* From the preceding figure you can see how ADO.NET Data Services fits into broader technology stack of WCF and LINQ.

**Reports of My Death Have Been Greatly Exaggerated**

Looking at the architecture of REST services and how ADO.NET Data Services implements this approach to designing services, you would be forgiven for thinking that there is no future for SOAP, or at least architectures that operate along the lines of discrete service operations. The greatest asset of a REST- based architecture is its pure elegance; like all the best ideas, it is devastatingly and beautifully simple. Yet you must consider what it cannot do, which is both its strength and its weakness.

**20**

C H A P T E R 1 N T H E F O U N D A T I O N S O F A D O . N E T D A T A S E R V I C E S

When Microsoft and other big vendors backed SOAP and WS- * standards, all parties were looking for standards that could work in any number of complex scenarios. It is the classic “But what if?” mindset that many architects adopt when they try to build future- proofed systems.

The reality of building an extensible model that can deal with all scenarios is that you build complexity into your architecture. This one-size-fits- all bloat is something you definitely feel when you implement services using SOAP, and fans of REST architectures will cry “You ain’t gonna need it” from the rooftops.

But be clear here. By choosing to design a service using REST, you are making some big decisions about what you will not need in the future. Table 1-1 looks at key differences between REST services and SOAP/WS- * service capabilities.

**Table 1-1.** *Capabilities of REST and WS- * Services* **Capability**

**REST Services**

**WS-* Services**

Addressing

Limited to simple topologies ad-

Available via WS- Addressing

dressed via URI and HTTP verb

Transport

HTTP and HTTPS

Any (for example, RPC and TCP/IP)

Encoding

Text only

Any (for example, binary)

Message Exchange

Request-reply only

Any (for example, duplex)

Pattern

Topology

Peer to peer

Any (for example, service broker)

Ordering

No support

Available via WS- ReliableMessaging

Transactions

No support

Available via WS- AtomicTransactions

Security

Only transport security via HTTPS

HTTPS, WS- Security,

WS- SecureConversation, and WS- Trust

When you look at this table, it is not surprising to see why REST services have become so commonplace for public- facing services on the Internet. In these scenarios, you only ever want to expose your service via HTTP, and you do not want to secure access to your services. You are not interested in atomic transactional support, or the order in which messages are sent and received. You are only interested in supporting simple request- response scenarios. However, services designed for internal consumption within an enterprise or business-to- business can look very different, and some of the additional capabilities of WS- * may be necessary in specific scenarios.

The reality is WS- * is not dead, nor is REST only suitable for public Internet- facing services.

As an architect, you have to look at the scenarios you face, determine the probability of change, and choose the appropriate tool for the job. The reality of future enterprise SOAs is that they will mix and match all these technologies, and in the Microsoft space they will share WCF as the common foundation for all services, regardless of which implementation best suits your current needs.

C H A P T E R 1 N T H E F O U N D A T I O N S O F A D O . N E T D A T A S E R V I C E S

**21**

**LINQ to Something**

So far this chapter has largely focused on describing ADO.NET Data Services from the outside: what ADO.NET Data Services looks like to design and consumes from a messaging perspective.

Internal to any service is an implementation, which in ADO.NET Data Services is achieved through a class named @]p]Oanre_a8P:.

The service contract ENamqaopD]j`han that @]p]Oanre_a8P: implements only one operation called Lnk_aooNamqaopBknIaoo]ca, and the implementation for this method is already written within the @]p]Oanre_a8P: class as part of ADO.NET Data Services. This operation wires up an HTTP verb and the inbound URI to executing a method in an interface called EMqanu]^ha8P:, which is defined in the Ouopai*Hejm subsystem of the .NET Framework.

The importance of executing queries against EMqanu]^ha8P: is that it enables developers to choose which underlying LINQ- based provider they wish to expose as a service through ADO.NET Data Services. Since .NET 3.5 SP1, the framework provides two implementations of EMqanu]^ha8P:: LINQ to SQL and LINQ to Entities. LINQ to SQL enables you to query a SQL

Server database, and LINQ to Entities uses the ADO.NET Entity Framework to enable you to query the conceptual model to manipulate data in an underlying data source. Alternatively, you can also write your own LINQ provider or use some of the many LINQ provider implementations freely available on the Internet, such as LINQ to LDAP for querying an LDAP data source.

Before describing EMqanu]^ha8P: further, it is important to understand some key technology concepts specific to LINQ.

N**Note** The general term “LINQ,” as mentioned previously, groups together several underlying implementations such as LINQ to Objects, LINQ to SQL, LINQ to Entities, LINQ to Datasets, and LINQ to XML. When you read the term LINQ, it is important to understand which implementation of LINQ is being referred to, as different flavors of LINQ have subtly different characteristics.

**Defining LINQ**

The beginning of this chapter described the key concept of set- based logic, where a set of data is manipulated using queries (such as those written in SQL). LINQ is a new feature of .NET 3.5

that brings the concepts of set- based logic into the .NET world.

At the heart of LINQ is a framework defined under the Ouopai*Hejm namespace, which when coupled with the new language constructs of C# 3.0 provides the ability to write LINQ

queries, either over objects held locally or over remote data sources.

The key features of C# 3.0 that are important to writing LINQ queries are extension methods and lambda expressions. **Extension methods** enable you to extend the methods of an existing type. For example, you could create an extension method to the Opnejc class called PkOpnejc=nn]u$%, which when called turns a string variable into a string array. **Lambda** **expressions** enable you to write an expression within a method signature that is evaluated at runtime. Lambda expressions are a shorthand way of writing a delegate.

LINQ provides classes that contain extension methods commonly referred to as **query** **operators**. Examples of LINQ query operators are Oaha_p, Sdana, and Cnkql>u. Many of these methods will feel familiar to SQL developers as much of the set- based logic in LINQ follows the same semantics as SQL. Query operators accept lambda expressions as a way of evaluating the input to the query operator to return an output.

**22**

C H A P T E R 1 N T H E F O U N D A T I O N S O F A D O . N E T D A T A S E R V I C E S

**LINQ to Local Data**

LINQ defines a class named Ajqian]^ha, which contains the query operators used to write LINQ

queries over local objects in memory. These query operators are extension methods to the EAjqian]^ha8P: interface, which is an existing .NET interface inherited by all generic collections, such as Heop8P:. Using extension methods in this way means that any type that inherits EAjqian]^ha8P: can be queried using LINQ. Objects that implement EAjqian]^ha8P: are collections of objects or XML documents loaded into memory. These two flavors of LINQ

are commonly referred to as LINQ to Objects and LINQ to XML, respectively.

Query operators defined in the Ajqian]^ha class typically accept an input collection and return an output collection. The contents of the output collection would depend on the conditions of the Lambda expression. A simple LINQ query is shown in Listing 1-4.

**Listing 1-4.** *Example LINQ Query Using Extension Methods and Lambda Expressions* qoejcOuopai7

qoejcOuopai*Hejm7

j]iaol]_a=lnaoo*@]p]*Sa^*O]ilhao*J]iaCajan]pkn

w

_h]ooLnkcn]i

w

op]pe_rkeÌ]ej$opnejcWY]nco%

w

opnejcWYj]iao9jasopnejcWYwOeikj(Fkdj(=jcd]n]`(Peiy7

opnejcWYhkjcj]iao9CapHkjcJ]iao$j]iao%7

bkna]_d$opnejcj]iaejhkjcj]iao%

w

?kjokha*SnepaHeja$j]ia%7

y

y

op]pe_opnejcWYCapHkjcJ]iao$opnejcWYj]iao%

w

r]nhkjcj]iao9j]iao*Sdana$j9:j*Hajcpd:0%7

napqnjhkjcj]iao*Pk=nn]u$%7

y

y

y

Executing this code would return two names: Simon and Angharad. The Sdana$% method is a query operator defined in Ajqian]^ha. The lambda expression it executes returns an output collection of string objects longer than four characters. The j variable is of type opnejc because the array j]iao is a string array. The Sdana$% query operator is able to be executed directly from the j]iao string array, because the string array inherits EAjqian]^ha8P:.

C H A P T E R 1 N T H E F O U N D A T I O N S O F A D O . N E T D A T A S E R V I C E S

**23**

Notice that the object hkjcj]iao is declared as type r]n. The r]n keyword in C# 3.0 is an implicit type. This means that it is strongly typed, taking the return type of the Sdana$%

method, which is the output collection of type EAjqian]^ha8opnejc:. Finally, the query operator Pk=nn]u$% is called to cast the output sequence to the type opnejcWY. This is an important step in the preceding code, because it is only here that the query is actually executed; this process is known as **deferred execution**, which can mislead developers who think that the result of the query is set on the line of code that returns the original output sequence.

**LINQ to Remote Data**

LINQ defines a class named Mqanu]^ha, which contains the query operators used to write LINQ

queries to remote data. These query operators are extension methods to the EMqanu]^ha8P: interface, which is an interface inherited by collections that **represent** the remote data source.

The query operators under the Mqanu]^ha class largely mirror those in the Ajqian]^ha class, meaning that to developers, the syntax for writing LINQ queries is the same whether you are querying local objects or remote data.

The EMqanu]^ha8P: objects that represent the underlying data source are objects provided by a LINQ implementation. The two LINQ implementations that come out the box with the

.NET Framework are LINQ to SQL and LINQ to Entities. LINQ to SQL translates LINQ queries into Transact SQL (T- SQL) for SQL Server. LINQ to Entities translate a LINQ query into Entity SQL (E- SQL) for the ADO.NET Entity Framework. E- SQL is a special form of SQL used by the ADO.NET Entity Framework to query the conceptual model defined by the ORM.

N**Note** It is possible to write your own LINQ provider by inheriting EMqanu]^ha8P:. Alternatively, as mentioned previously, many LINQ providers are freely available on the Internet, such as LINQ to LDAP, used to translate LINQ queries into LDAP queries.

A LINQ implementation provides EMqanu]^ha8P: classes containing implementation details to interpret a query for a specific data source. For example, LINQ to SQL provides classes such as P]^ha8P: to represent tables of data in SQL Server, providing specific methods to execute against a table of SQL Server data.

Using LINQ to query remote data sources is very similar to querying in- memory objects, but for one extra task; you must develop special entity classes that represent the entities stored in your underlying database. These entities map C# types to the underlying data structure. In LINQ to SQL, this is achieved by attaching attributes to the types in your entity, specifying the columns and key constraints in the underlying tables. This metadata is used by LINQ to SQL to understand how to translate the LINQ query into T- SQL.

The extra work of generating entity types for your data source is alleviated by the provision of tools to automatically generate these classes based on the structure of the data source itself.

From within Visual Studio you can generate LINQ to SQL classes from a SQL Server database and use the visual designer to manipulate the created classes. Similarly, the ADO.NET Entity Framework provides a designer for creating a conceptual model of your entities, which inherit from EMqanu]^ha8P:.

The EMqanu]^ha8P: classes generated either by using LINQ to SQL or LINQ to Entities are wrapped in a context class (named @]p]?kjpatp for LINQ to SQL or K^fa_p?kjpatp for LINQ to

**24**

C H A P T E R 1 N T H E F O U N D A T I O N S O F A D O . N E T D A T A S E R V I C E S

Entities). It is this class that is wired into the ADO.NET Data Services @]p]Oanre_a8P: service implementation, where P is your strongly typed context object. The WCF service implementation of ADO.NET Data Services translates the inbound URI and HTTP verb to a LINQ query against your chosen EMqanu]^ha data source within the Lnk_aooNamqaopBknIaoo]ca method.

This LINQ query is then interpreted by the underlying LINQ implementation to execute the query native to the data source.

**LINQ TO SQL VS. LINQ TO ENTITIES**

You may be wondering at this point why there are two implementations of LINQ that work for databases in the .NET Framework? Either will work with ADO.NET Data Services, but which one should you choose?

The key difference between LINQ to SQL and LINQ to Entities is that LINQ to Entities provides a conceptual model for your database, whereas LINQ to SQL works much more closely with the relational data model of your database. The extra layer of abstraction LINQ to Entities provides from the structure of the database itself enables you to design an object- oriented representation (conceptual model) of your relational database. Queries written in LINQ to Entities are executed against this conceptual model using E- SQL. The entity framework handles mapping between the conceptual model of your entities and the relational model in your database using an ORM, thus addressing an impedance mismatch that can occur between how you ideally want to model the data in the database and how you want represent an object model in your code.

LINQ to SQL has limited mapping capabilities and unlike LINQ to Entities only works with SQL Server.

However, if you do not have a big impedance mismatch between your database design and your object model and you are using SQL Server, LINQ to SQL is a simpler and therefore quicker option to use for development.

**Summary**

This chapter covers a lot of ground in the .NET field because ADO.NET Data Services touches so many concepts and technologies. Clearly, there is much to take in and think about here: the ramifications of REST on the world of service orientation, and the contribution of both WCF

and LINQ to the architecture of ADO.NET Data Services and the wider enterprise.

ADO.NET Data Services is a great example of the whole being more valuable than the sum of its parts; the concepts of REST and the implementation of ADO.NET Data Services are devastatingly elegant. When you write your first REST service and come to terms with what it really means to your world, you may well ask yourself, “What do I do now?” It does indeed feel so very simple, but it is always possible to create a bad design regardless of the technologies you are using.

Developing services using ADO.NET Data Services enables you to focus on important aspects of service design that in the past may have been ignored due to the amount of heavy lifting needed elsewhere. Focus on the relational database design to ensure the best structure for your data store. Focus on the object model design to ensure the most natural programming model. Focus on the design of your service for easy client consumption by targeting the best data formats and URI structures. Finally, learn when and when not to apply a REST

service architecture.

C H A P T E R 2

Addressing RESTful ADO.NET

Data Services

**I**f you’re a developer, you probably want to learn everything about ADO.NET Data Services as quickly as possible so you can implement it in your company. However, as with most software development that is undertaken, you should observe certain principles. Architecturally, ADO.

NET Data Services is a strange beast because it’s a technology that really makes you think about your resources as assets and how to exploit them. In fact, the way that you expose these is actually quite easy. To understand ADO.NET Data Services, you need to forget how you’d traditionally expose services as RPC calls. Luckily, guidelines exist for covering the design of your service.

The initial part of this chapter sets the scene by examining the differences between REST

and traditional web service programming, as well as the RESTful design tenets that should be applied when developing your services.

The chapter goes on to explain on how to configure your environment with the “latest and greatest” technology from Microsoft. An introductory exercise then shows you how to create your first data service. Through an examination of this data service, you’ll learn about the features of the query string that is the heart of ADO.NET Data Services and how it provides RESTful addressability features through URLs. A thorough understanding of this query string and its expression language is required before you can attempt to write your own data service interface.

The topics that will be discussed in this chapter are as follows: s **Brief history of where we are**: *In this discussion, you’ll learn how services have evolved to what they are today and where the RESTful service fits into modern services.*

 *s **Getting started**: Set up your environment so you can follow along with the rest of this book.

s **Creating your first data service**: This exercise provides a step-by- step guide to create the Northwind service that will be used throughout this chapter and the book.

s **Addressing data**: See how data is described by ADO.NET Data Services in the form of resource sets, resources, and links in order to promote a uniform addressable interface for the data.

s **Data representation**: The format of data exposed by the service can be changed without changing any server- side code.

**25**

**26**

C H A P T E R 2 N A D D R E S S I N G R E S T F U L A D O . N E T D A T A S E R V I C E S

s **Formulating data service queries**: *Learn how to formulate URL queries using all the standard query operations: behpan, atl]j`, knàn^u, pkl, and ogel.*

 ***Brief History of the Web Service**

If we look at how services on the Web have evolved over the last 15 years, they have actually been built in layers, with each layer solving different issues and being more advanced than the last. It all started when corporations realized that the Web is essentially a network that they could use to freely exchange data internally between their offices and trading partners. Many of these corporations chose the HTTP protocol as the mechanism to transfer data over the Web. This was partly because of the protocol’s abilities to penetrate corporate firewalls as well as being SGML based, so it was essentially platform/language agnostic. However, using HTTP

as a remote programming model caused its own problems because the protocol is essentially very simple and doesn’t contain all the attributes required to call objects remotely. The big software corporations, recognizing this limitation, began working on the Simple Object Access Protocol (SOAP), which would extend HTTP capabilities to allow objects to be called remotely over HTTP. This was the first layer added atop HTTP. In subsequent years, other challenges arose around transaction handling, addressability, large payloads, and so on that required yet another set of standards to be introduced (WS*). This again added another layer as shown in Figure 2-1.

WS*, Circa 2005

SOAP, Circa 2000

HTTP, Circa 1995

**Figure 2-1.** *HTTP protocol layers over the years* As an analogy to describe the current state of web services, nowadays the service architectures for many corporations reassemble that of Rome, which is built upon so many generations of different architectures that road engineers sometimes have to wait years to dig up certain parts of the city while archeologists study the implication of doing so. In fact, to even create

![Image 7](index-34_1.jpg)

C H A P T E R 2 N A D D R E S S I N G R E S T F U L A D O . N E T D A T A S E R V I C E S

**27**

a simple modern web service such as WCF requires an understanding of various protocols and architectural styles. This has caused some software developers to ignore new standards and stick with what they know. If you take a look at the Web Services 3.0 .NET programming model shown in Figure 2-2, this point is underscored: even excluding the ADO.NET Data Services assemblies, the diagram is extremely complex.

**Figure 2-2.** *Web Services 3.0 standards*

Finally, the biggest problem with traditional web services is they don’t interact well with the Web, for two primary reasons: HTTP verb usage and the scoping information of the request.

**HTTP Verb Usage**

There is no way to determine the actual operation of a traditional web service call without looking into the body of the message. This is because web service SOAP requests use the HTTP

POST verb to transport requests to endpoints. In these requests, the actual method name is stored in a special HTTP header called SOAPMethodName, as shown in Listing 2-1\. The SOAP

parser takes the SOAPMethodName and the parameters of the call and executes this against the service. In this example, a GET type request is being performed against the data source, as indicated by the cap included in the method name, but the request could easily be something

**28**

C H A P T E R 2 N A D D R E S S I N G R E S T F U L A D O . N E T D A T A S E R V I C E S

else like Napneara>]h]j_a, CapBkk>]h]j_a, K^p]ej>]h]j_a, and so forth. The only way for the outside world to know the type of operation that is being performed against the underlying data source is to have a standard convention for naming SOAP methods. The issue here is that developers have full control of this name, and many don’t follow the same conventions.

Another potential problem is that developers can program what they like in the execution of the operation, and the SOAP parser will freely allow this. For example, a @AHAPA operation could be executed even though the method name has something to do with data retrieval.

These points cause confusion for the consumer of the service.

**Listing 2-1.** *SOAP Request Header*

LKOP+k^fa_pQNEDPPL+-*-

Dkop6sss*bkk*_ki

OK=LIapdk`J]ia6qnj6àrahkl)_ki6E>]jgcap>]h]j_a

?kjpajp)Pula6patp+tih

?kjpajp)Hajcpd6/,,

**Scoping Information**

The second reason traditional web services don’t interact well with the Web is that the scope of the request being made to the traditional web service isn’t clear. This is because SOAP methods are constructed using verbs that act upon the resources. Table 2-1 shows some examples of typical web service methods.

**Table 2-1.** *Typicial Web Service Methods*

**Method**

**Action**

capQoan$%

Gets a single user

]``Qoan$%

Adds a single user

àhapaQoan$%

Deletes a user

o]raQoan$%

Saves a user

heopQoano$%

Lists users

capBhecdp@ap]eho$%

Gets flight details

^kkgBhecdp$%

Books a flight

As you go down the list, it’s increasing difficult to determine the scope of the request being performed. For instance, in the first three examples, you can safety assume that the requesting application is acting on data for a single user. However, what if the user object has the following shape:

QoanK^fa_p

Lanokj]h@ap]eho

=``naooao

Dkia

>ehhejc

C H A P T E R 2 N A D D R E S S I N G R E S T F U L A D O . N E T D A T A S E R V I C E S

**29**

This is where the scoping information is difficult to determine because the application may only be allowed to update the address details part of the user object. If the method name is called O]raQoan$%, you can guess that this is for saving user details, but which details aren’t clearly defined in the method. The omission can be overcome by having a separate method for each operation against each part of the user object. However, this isn’t practical or efficient.

These issues make it difficult for firewall and security administrators to determine which requests should be allowed into the network: essentially everything is a POST with an unclear scope. What normally happens is that network administrators just allow all HTTP traffic in, which negates the original reason for allowing HTTP traffic to flow through corporate firewalls in the first place.

**What Makes a Service RESTful?**

As outlined in the first chapter, we try to avoid a debate of whether REST services are better than traditional web services; instead, we prefer to believe that web services can live side by side with RESTful services. Revisiting the history of web services, we can see that these services have been built in layers for a reason: they primarily solve problems in the application services space. RESTful services, on the other hand, are quite different because they expose data- centric services to clients. In some cases traditional web services should be used, and in other cases, RESTful services should be used. The main benefit of ADO.NET Data Services is that it is built upon the WCF framework, which allows extensibility so that you can plug in features of a traditional web service that might be required. To learn how to develop RESTful services, the first step is to understand what makes a service RESTful. The term “representational state transfer (REST)” was first coined in a dissertation by Roy Thomas Fielding.1 In his work, Fielding reviewed today’s modern web architecture to drive a different architecture style that would enable developers to work with the Web instead of against it.

The best practical description for Fielding’s work comes from Sam Ruby and Leonard Richardson.2 These authors acknowledge that REST is only a design approach that should be applied as a general guideline to HTTP- based service development. To describe the architecture approach, they formalize the term **Resource- Oriented Architecture**. Resource- Oriented Architecture describes the tenets or rules behind creating RESTful services. These tenets are outlined in Table 2-2 and discussed in a little more detail next.

1\. Roy Thomas Fielding, “Architectural Styles and the Design of Network- Based Software Architectures”

(PhD dissertation, University of California, Irvine, 2000), Chapter 5.

2\. Sam Ruby and Leonard Richardson, *RESTful Web Services* (Sebastopol, CA: O’Reilly, 2007)

**30**

C H A P T E R 2 N A D D R E S S I N G R E S T F U L A D O . N E T D A T A S E R V I C E S

**Table 2-2.** *Tenets of REST*

**Tenet**

**Overview**

HTTP method

Method information is kept in the HTTP header, not in the body of the request.

Resource based

Resources are expressed as “services” that clients consume.

Addressability

The scoping information is kept in the URL.

Relationships

How the data relates to each other is expressed in ADO.NET Data Services by resource links according to the CSDL.

Statelessness

No stateful messages are exchanged between resources.

**HTTP Method**

In ADO.NET Data Services, the method information that describes the operation being performed follows the HTTP standard and is kept in the HTTP header. These operations, such as HTTP GET, DELETE, PUT, and POST, relate directly to the CRUD operation that is being performed against the resource.

**Resources**

Anything can be a resource: user, address, product, product categories, and so on. These resources are expressed in ADO.NET Data Services as entities according to the Conceptual Schema Definition Language (CSDL) specified in the Entity Data Model (EDM).

**Addressability**

The addressability of resources is specified in the URL with the ability to navigate and filter different resources using data services operations such as behpan, pkl, ogel, and knàn^u.

**Relationships**

This refers to how data relates to each other, which is specified by a collection of URLs that are returned against each entity. These URLs act as links that describe how to navigate to related entities. For example, a customer might contain a relationship link element such as 8hejg dnab9?qopkiano$#=HBGE#%+Knàno:, which a consumer of the service can put into a URL to navigate to the orders of a customer.

**Statelessness**

Each HTTP request in data services is stateless, which promotes scalability of a solution. There is some overhead to this because of the repeatable data that must be sent in each request. This problem is combated by caching requests on the client using a data context to avoid repeated requests and smaller payloads to the server.

C H A P T E R 2 N A D D R E S S I N G R E S T F U L A D O . N E T D A T A S E R V I C E S

**31**

**Getting Started: Setting Up the Environment**

The first step in creating your first data service is to ensure that you have all the prerequisites that are required for your machine. Throughout this book, you will undertake two types of development exercises: local and enterprise. Local development doesn’t consist of any of the enterprise server products such as BizTalk, so the Windows operating system can be either Vista or XP. We recommend that you install a server- level operating system such as Windows 2003 for enterprise development, which is outlined in later chapters. Therefore, it makes sense to install Windows 2003 now for local development instead of later.

The local development environment should consist of the following software and hardware components:

s **Hardware**:

s '(ZPROCESSOR

s !TLEAST'"OF2!-

s '"(ARDDRIVESPACE

s **Software**:

s -ICROSOFT7INDOWS8030-ICROSOFT7INDOWS6ISTA30-ICROSOFT7INDOWS

R2 (Enterprise)

s )NTERNET)NFORMATION3ERVICES

s 6ISUAL3TUDIO

s 6ISUAL3TUDIO30

s 31,3ERVER%XPRESS%DITIONWITH!DVANCED3ERVICES30

s -ICROSOFT.%4&RAMEWORK30

s )NTERNET%XPLORERORLATER

s 3ILVERLIGHT3$+REQUIREDFOR#HAPTER

s %XPRESSION"LENDOPTIONAL

**Visual Studio 2008 Components**

ADO.NET Data Services is part of the ADO.NET 3.5 Service Pack 1 that resides in Visual Studio 3ERVICE0ACK4HISSERVICEPACKISMORELIKEAMAJORRELEASEOF6ISUAL3TUDIODUETOTHE

number of software updates and new concepts that are introduced in it. The service pack is outlined in detail in the following MSDN web page: dppl6++iòj*ie_nkokbp*_ki+aj)qo+ropqèk+

lnk`q_po+__1//003*]opx. When the service pack is installed, it registers a number of ADO.NET

3.5 assemblies and new Visual Studio templates (shown as new project icons and project item icons). The ADO.NET Data Services Visual Studio project item can be added to new or existing ASP.NET 3.5 Web Site projects.

**32**

C H A P T E R 2 N A D D R E S S I N G R E S T F U L A D O . N E T D A T A S E R V I C E S

**Development Approach**

ADO.NET Data Services has a built- in synergy with WCF services because a WCF service contains binding configuration that is stored in the sa^*_kjbec file and the actual service runs within a host, which in ADO.NET Data Services’ case is Internet Information Server (IIS). As discussed in Chapter 1, ADO.NET Data Services server operations consist of two parts. The first part is the static ADO.NET Data Services layer that implements URL translation, wire formats for data representations, and extensibility points using interceptors and service operations. The second part is the actual data source that is being surfaced to the data service. To promote a transparent layer that can be used to expose different types of sources, all communication between the data source and the data service is made by the provider implementing two interfaces: EMqanu]^ha8P: or EQl`]p]^ha8P:.

When developing a data service, you first must decide how you will expose your data source to the outside world. This choice is dependent upon the type of data source and the operations that you want to perform on the source. There are currently four ways to expose your data source to the data service:

**1.** Entity Framework

**2.** ,).1TO31,

**3.** Surfacing custom data sources using CLR classes **4.** Creating a custom EMqanu]^ha8P: provider to surface a custom data source Entity Framework

The first option is to use the Entity Framework. The Entity Framework is a first- class implementation of the EDM. When used, URLs are converted to Entity Framework Object Services calls, which then interact with the underlying data source. This approach is specific to the Entity Framework for when the underlying data model is a relational data source. ADO.NET

Data Services enables this interaction by providing custom attributes that map the EDM

TO#,2OBJECTS7HENA52,QUERYISEXECUTEDITISTHENCONVERTEDTOA,).1QUERYWHICH

returns a projected list of objects based upon the request. This topic will be discussed further INTHEh,ANGUAGE)NTEGRATED1UERY3UPPORTvSECTIONIN#HAPTER4HE%NTITY&RAMEWORK

is usually the easiest choice to surface a CRUD (Create, Read, Update, Delete) data service because it has built- in support for both the EMqanu]^ha8P: and EQl`]p]^ha8P: interfaces. In addition it has an extensive set of tools that can be used to change how entities are mapped to the underlying data source. An example of how to surface a data source using the Entity Framework provider is demonstrated in this chapter.

LINQ to SQL

4HE,).1TO31,OPTIONCANBEUSEDWHENTHEUNDERLYINGDATASOURCEIS31,3ERVERANDYOU

don’t want to have the extra configuration of the Entity Framework (i.e., you just want to expose your database model). The other reason could be that your company has a policy to NOTUSE%NTITY&RAMEWORKBECAUSEITISQUITENEWCOMPAREDTO,).1TO31,7HENEXPOS-INGA31,3ERVERDATASOURCETHETOOLSUPPORTFOR,).1TO31,ISSIMILARTOTHATOFTHE%NTITY

C H A P T E R 2 N A D D R E S S I N G R E S T F U L A D O . N E T D A T A S E R V I C E S

**33**

&RAMEWORKANDTHEDATASOURCECANBEQUICKLYEXPOSED4HEKEYDIFFERENCEISTHAT,).1TO

31,DOESNTHAVEACONCEPTUALLAYERTHATCANBEUSEDTOCHANGEHOWTHEENTITIESAREMAPPED

TOTHE31,3ERVERTABLES4HEMAINISSUEWITHUSINGTHISPROVIDERISTHATTHE,).1TO31, designer will only generate an EMqanu]^ha8P: interface. To enable update, insert, and delete operations, you must manually implement the EQl`]p]^ha8P: interface. In Chapter 4, we dem-ONSTRATEHOWTOEXPOSEA31,3ERVERDATASOURCEUSINGTHE,).1TO31,PROVIDERALONGWITH

a code sample of the EQl`]p]^ha8P: interface.

Surfacing Custom Data Sources Using CLR Classes

When the data source is something other than a relational database (e.g., an XML document, Excel spreadsheet, or another custom data sources), we need to manually query these data sources and return a collection of objects that support the EMqau]^ha8P: interface. To do this we must manually craft CLR classes that form the entities that are exposed. We provide a walkthrough of how to expose such a data source in the final section of this chapter, “Surfacing Custom Data Sources Using CLR Classes.” This method of surfacing a data source is limited because there is no way to capture what exactly is being queried on the data source, so what tends to happen is that you need to load a complete list of entities in memory by a static method. Therefore, this option should only be used for mocking up data sources or for small lightweight data services.

Implementing IQueryable<T> Custom Provider to Surface a Custom Data Source Unfortunately, the final method of surfacing a data source is also the most complex. As indicated in the last method, there is no way of knowing what data is being queried because we cannot access the query expression tree that is sent to the data source. Therefore, we have to load the full collection of entities into our custom data store first. The way around this is to build an EMqanu]^ha8P: provider that can be used to intercept the query and transpose this into a query statement that the underlying data source understands. This is how the

%NTITY&RAMEWORKAND,).1TO31,PROVIDERSWORK5NDERTHECOVERSTHEYBOTHIMPLEMENT

EMqanu]^ha8P: providers that take the query expression tree provided by data services and MAPTHISTOEITHERA31,3ERVERQUERYORASTOREDPROCEDURECALL4HELOGICBEHINDHOWTHE

query statement is constructed from the query expression tree involves implementing several interface layers and is by no means a small task (it could take months of development). This is the last option you should consider, and it could be used in the following situations: s 4HEUNDERLYINGDATASOURCEIMPLEMENTSANONn31,QUERYLANGUAGE

s 4HEREISNO%NTITY&RAMEWORKPROVIDERFORTHEDATASOURCE

s 4HESTATICINMEMORYDATASOURCEOPTIONNEEDSTOBEIMPLEMENTEDFORALARGEDATASET

A practical example that springs to mind is to implement an EMqanu]^ha8P: provider that maps a data service RESTful query to a Lightweight Directory Access Protocol (LDAP) query.

LDAP is used to query Active Directory for users and computers in a domain. These entities (users and computers) are resources like customers and orders in a database, so having a standard RESTful interface that can be used from a browser becomes a useful tool for a system administrator.

**34**

C H A P T E R 2 N A D D R E S S I N G R E S T F U L A D O . N E T D A T A S E R V I C E S

An overview of the ADO.NET Data Services architecture is illustrated in Figure 2-3.

Static Data Service

GET

PUT

POST

DELETE

ADO.NET Data Service

URL and Verb

Payload Formats

Interceptors

Service Operations

Translation

Data Access Components

IQueryable<T>

IUpdatable<T>

Data to Be Surfaced

Data Source Providers

ADO.NET Entity

Customer CLR-Based

LINQ to SQL

Framework

Model

SQL

Server

Oracle Database

**Figure 2-3.** *ADO.NET Data Services Overview*

Following are exercises that provide step-by- step instructions on how to create your first data service using the Northwind database, which is exposed using the ADO.NET Entity

&RAMEWORKPROVIDER4HESESTEPSWILLWORKWITHANYVERSIONOF6ISUAL3TUDIOINCLUDING

Visual Studio Standard, Professional, and Team Edition. The Northwind database that the data SERVICEUSESCANRESIDEON31,3ERVER$EVELOPER3TANDARDOR%NTERPRISE%DITIONSORTHE

31,3ERVER%XPRESS%DITIONWITH!DVANCED3ERVICES30

The Northwind data service that we create in these exercises will be consumed by various clients throughout the book. To promote reuse we have purposely not included any user interface (UI) components in the data services project. When creating your own data services, it is best practice to follow this approach and separate the UI and data services into their own

![Image 8](index-42_1.jpg)

C H A P T E R 2 N A D D R E S S I N G R E S T F U L A D O . N E T D A T A S E R V I C E S

**35**

projects. This enables the data service to be easily consumed by multiple UI interfaces such as

.NET clients, Silverlight, and ASP.NET AJAX clients.

**EXERCISE 2- 1: CREATING THE ASP.NET DATA SERVICE PROJECT**

This exercise outlines how to create a C# ASP.NET Web Site project that you will use to host your Northwind data service. When creating the service, you need to surface an underlying data source that the service operates on.

To keep this exercise simple, you will use the Northwind database, which is included in most Microsoft examples.

This database has a simple relational structure that consists of tables such as Lnk`q_po, ?qopkiano, Knàno, Knàn@ap]eho, and Oqllheano as shown in Figure 2-4\. Please refer to this model to understand the shape of the responses from the service. You will use the Entity Framework, which will provide an autogenerated LINQ to Entities layer. The completed Northwind data service can be downloaded from the Apress web site (dppl6++sss*

]lnaoo*_ki+^kkg+okqn_a_kà); you’ll find it in the JknpdsejÒanre_a folder.

**Figure 2-4.** *Northwind database structure*

**1.** Download the Northwind and pubs sample databases from dppl6++sss*ie_nkokbp*_ki+`ksjhk]Ò+

àp]eho*]olt;b]iehuè9,22-2.-.),/12)02=,)4@=.)AA>?1/=24,/0"èolh]uh]jc9en, and install the sample databases by double- clicking the OMH.,,,O]ilha@^*ioe file. Accept all default options in the installer and click Finish.

![Image 9](index-43_1.jpg)

**36**

C H A P T E R 2 N A D D R E S S I N G R E S T F U L A D O . N E T D A T A S E R V I C E S

**2.** Attach the Northwind database to the SQL Server Express Edition instance by first opening SQL Server 2005

Management Studio Express: select File ¢ All Programs ¢ Microsoft SQL Server 2005 ¢ SQL Server Management Studio Express, and click the Connect button to establish a connection to the *Xomhatlnaoo SQL

Server Instance. In the left pane of the window you will see an explorer tree; right- click the Databases node and select Attach. The Attach Databases dialog will appear; click Add, browse to _6XOMHOanran.,,, O]ilha@]p]^]oaoXJknpdsej`, and click OK.

**3.** In Visual Studio 2008, create a new C# ASP.NET Web Site project by selecting File ¢ New ¢ Project. Select the ASP.NET Web Site Visual Studio project template and enter **NorthwindService** as the project name.

**4.** Remove the àb]qhp*]olt page from Solution Explorer: right- click àb]qhp*]olt and select Exclude from project.

**5.** Add a database connection to Visual Studio by selecting Tools ¢ Connect to Database. In the Add Connection dialog, enter your local SQL Server details and select the Northwind database from the Database name drop- down list. Click OK.

**6.** Add the Entity Data Model project item to the project from Solution Explorer by right- clicking the ASP.NET project name and selecting Add New Item. In the Visual Studio template dialog, select the Data project category.

Highlight the ADO.NET Entity Data Model project item template and name the item JknpdsejÌkàh*àt.

**7.** The Entity Data Model Wizard dialog will appear. From this dialog select the Generate from Database option as shown in Figure 2-5, and click Next.

**Figure 2-5.** *Generate from Database option*

**8.** The next dialog in the wizard specifies the connection to the database and the name of the Data Services Entities connection string that will be placed in the sa^*_kjbec file. In this dialog, choose the Northwind database connection from the Data Connection drop- down and enter **NorthwindEntities** in the text box.

Click Next.

**9.** The final dialog specifies what parts of the database need to be generated. Select all tables as shown in Figure 2-6. Enter **NorthwindModel** as the name of the model namespace that needs to be generated. Click Finish.

![Image 10](index-44_1.jpg)

C H A P T E R 2 N A D D R E S S I N G R E S T F U L A D O . N E T D A T A S E R V I C E S

**37**

**Figure 2-6.** *Northwind database tables to generate* N**Note** If you review the Entity Data Model that has been generated, you will notice that there isn’t an entity for the ?kjpajp=__kqjp and ?qopkian?qopkian@aik tables. This is because many-to- many tables are automatically ignored by the Entity Framework in the conceptual model. This is similar to how you would create business objects because many-to- many database links are not normally created as separate objects, rather they are encapsulated within the object itself.

Now that you have added database access to the project, the next thing you have to do is create the actual data service and enable security access to it. The service is locked down by default and doesn’t expose any entity set or metadata. For security purposes, you need to explicitly enable the access to the service in the Ejepe]hevaOanre_a$% method. When you specify the security permissions, you have the option to change read/write security settings for individual entity sets that are exposed. However, in the case of this example, you will grant full access to all entity sets by using “*” in the security settings.

![Image 11](index-45_1.jpg)

**38**

C H A P T E R 2 N A D D R E S S I N G R E S T F U L A D O . N E T D A T A S E R V I C E S

**EXERCISE 2- 2: ENABLING ACCESS TO YOUR DATA SERVICE**

The steps in this exercise outline how to create a data service and enable security access.

**1.** Add the ADO.NET Data Service item to the project from Solution Explorer by right- clicking the ASP.NET project name and selecting Add New Item. In the Visual Studio template dialog, select the Web category from the left- hand pane. Highlight the ADO.NET Data Service project item and name it Jknpdsej`*or_, as shown in Figure 2-7.

**Figure 2-7.** *ADO.NET Data Services component*

**2.** Open the Jknpdsej`*_o file and locate the PK@K code section at the start of the class. This is the K^fa_p?kjpatp generic type that the service will operate upon. Replace the PK@K with JknpdsejÀjpepeao.

**3.** Now locate the Ejepe]hevaOanre_a function and add the lines _kjbec*OapAjpepuOap=__aoo) Nqha$&(AjpepuOapNecdpo*=hhNa]`% and _kjbec*OapOanre_aKlan]pekj=__aooNqha$&(

Oanre_aKlan]pekjNecdpo*=hh%; this is shown in Listing 2-2.

**Listing 2-2.** *Permissions Access Script*

qoejcOuopai7

qoejcOuopai*?khha_pekjo*Cajane_7

qoejcOuopai*@]p]*Oanre_ao7

qoejcOuopai*Hejm7

qoejcOuopai*Oanre_aIkàh*Sa^7

qoejcOuopai*Sa^7

j]iaol]_aJknpdsejÒanre_a

w

lq^he__h]ooJknpdsej`6@]p]Oanre_a8JknpdsejÀjpepeao:

![Image 12](index-46_1.jpg)

C H A P T E R 2 N A D D R E S S I N G R E S T F U L A D O . N E T D A T A S E R V I C E S

**39**

w

++Pdeoiapdkèo_]hhàkjhukj_apkejepe]hevaoanre_a)seàlkhe_eao*

lq^he_op]pe_rkeÈjepe]hevaOanre_a$E@]p]Oanre_a?kjbecqn]pekj_kjbec%

w

_kjbec*OapAjpepuOap=__aooNqha$&(AjpepuOapNecdpo*=hhNa]`%7

_kjbec*OapOanre_aKlan]pekj=__aooNqha$&(

Oanre_aKlan]pekjNecdpo*=hh%7

y

y

y

**4.** To enable the project to navigate to the service, set the service to be the default project item from Solution Explorer by right- clicking Jknpdsej`*or_ and selecting Set as Start Page from the context menu.

**5.** You need to turn off the automatic feed capability in IE 7 because the default data representation of the data service is Atom, which IE 7 will try to display using its feed reader, which will prevent you from reviewing the text of the service. To disable the feed reader in IE 7, from the Tools menu select Internet Options. Click the Content Tab. Click Settings and uncheck the Turn on feed reading view option as shown in Figure 2-8.

**Figure 2-8.** *Turning off the IE 7 feed reading view option*

**40**

C H A P T E R 2 N A D D R E S S I N G R E S T F U L A D O . N E T D A T A S E R V I C E S

Exercise 2- 2 ends with a fully working data service. To test this service in Visual Studio SIMPLYPRESS#TRL&4HEFIRSTIMPRESSIONTHATYOUPROBABLYHAVEISh4HATWASEASYv This is because the ADO.NET Data Services team has hidden the ABCs (address, binding, and contract) of WCF away from you.

**Trying the New Data Service**

Understandably you are probably itching to try out the new data service. A data service can be used by various .NET clients as discussed in later chapters. You’ll see how to consume the service using a simple Windows Console (Chapter 3), an AJAX client (Chapter 5), a Popfly BLOCK#HAPTER 3ILVERLIGHT#HAPTER AND"IZ4ALK#HAPTER (OWEVERTHEEASIESTWAYTO

understand the data service is to simply query it using a browser. A data service URL has three main components:

s **Data Service URL**: This is typically the first part of the URL that points to the data service (e.g., dppl6++dkop+JknpdsejÒanre_a+Jknpdsej`*or_). All data service URLs end by default with the *or_ extension.

s **The entity set name**: The entity set name is an optional parameter to the URL. If the entity set name is included in the URL, all entities of that entity set are returned (e.g.,

+?qopkiano would return all customers). To return a single entity, the entity keys can be included in parentheses after the entity set name. Additional query expressions are also allowed to further filter the data that is returned.

s **Navigation property**: The navigation property can be placed after the entity set to indicate traversal of a relationship, which is defined by a + (slash). The navigation to another entity then allows query strings to be executed against the traversed entity set.

When traversing further relationships using the +, the data shape that is returned will change based upon the navigation property specified.

To interact with the data service you’ve created in the preceding exercises, just make SURETHATYOUHAVESTARTEDTHEPROJECTBYPRESSING#TRL&WHICHWILLOPENUPABROWSERAND

navigate to the home page of the service, which will be dppl6++hk_]hdkop6Wn]j`kilknpY+

Jknpdsej`*or_.

Query 1: Entity Sets Exposed by the Service

The home page of the data service lists all the entity sets that are exposed by it as shown in Listing 2-3\. The document is returned using the default serialization format, which is Atom.

When the browser is used to query the data service, this is the only format supported.

**Listing 2-3.** *Entity Sets Exposed by the Data Service* 8oanre_atih6^]oa9dppl6++hk_]hdkop+Jknpdsej`@]p]Oanre_a£

+Jknpdsej`*or_+tihjo6]pki9dppl6++sss*s/*knc+.,,1+=pkitihj£

o6]ll9dppl6++sss*s/*knc+.,,3+]lltihj£

o9dppl6++sss*s/*knc+.,,3+]ll:

8skngol]_a:

8]pki6pepha:@ab]qhp8+]pki6pepha:

C H A P T E R 2 N A D D R E S S I N G R E S T F U L A D O . N E T D A T A S E R V I C E S

**41**

8_khha_pekjdnab9=__kqjp:

8]pki6pepha:=__kqjp8+]pki6pepha:

8+_khha_pekj:

8_khha_pekjdnab9?]packneao:

8]pki6pepha:?]packneao8+]pki6pepha:

8+_khha_pekj:

8_khha_pekjdnab9?kjp]_p:

8]pki6pepha:?kjp]_p8+]pki6pepha:

8+_khha_pekj:

8_khha_pekjdnab9?qopkian@aikcn]lde_o:

8]pki6pepha:?qopkian@aikcn]lde_o8+]pki6pepha:

8+_khha_pekj:

8_khha_pekjdnab9?qopkiano:

8]pki6pepha:?qopkiano8+]pki6pepha:

8+_khha_pekj:

8_khha_pekjdnab9Ailhkuaao:

8]pki6pepha:Ailhkuaao8+]pki6pepha:

8+_khha_pekj:

8_khha_pekjdnab9Knàn[@ap]eho:

8]pki6pepha:Knàn[@ap]eho8+]pki6pepha:

8+_khha_pekj:

8_khha_pekjdnab9Knàno:

8]pki6pepha:Knàno8+]pki6pepha:

8+_khha_pekj:

8_khha_pekjdnab9Lnk`q_po:

8]pki6pepha:Lnk`q_po8+]pki6pepha:

8+_khha_pekj:

8_khha_pekjdnab9Nacekj:

8]pki6pepha:Nacekj8+]pki6pepha:

8+_khha_pekj:

8_khha_pekjdnab9Odellano:

8]pki6pepha:Odellano8+]pki6pepha:

8+_khha_pekj:

8_khha_pekjdnab9Oqllheano:

8]pki6pepha:Oqllheano8+]pki6pepha:

8+_khha_pekj:

8_khha_pekjdnab9Pannepkneao:

8]pki6pepha:Pannepkneao8+]pki6pepha:

8+_khha_pekj:

8_khha_pekjdnab9Pn]jo]_pekj:

8]pki6pepha:Pn]jo]_pekj8+]pki6pepha:

8+_khha_pekj:

8+skngol]_a:

8+oanre_a:

**42**

C H A P T E R 2 N A D D R E S S I N G R E S T F U L A D O . N E T D A T A S E R V I C E S

Query 2: Querying Multiple Entities

The next query to try is to navigate to one of the entity sets that has been exposed. This is achieved by simply adding +Oqllheano onto the end of the URL, resulting in dppl6++hk_]hdkop+

Jknpdsej`@]p]Oanre_a+Jknpdsej`*or_+Oqllheano. This will return all the supplier entities that are stored in the Northwind database as shown in Listing 2-4.

**Listing 2-4.** *List of Entities Within an Entity Set* 8;tihranoekj9-*,aj_kèjc9Ïqpb)4Ïop]j`]hkja9uao;:

8baàtih6^]oa9dppl6++hk_]hdkop+Jknpdsej`@]p]Oanre_a£

+Jknpdsej`*or_+tihjo6`9dppl6£

++o_dai]o*ie_nkokbp*_ki+]`k+.,,3+,4+`]p]oanre_aotihj£

o6i9dppl6++o_dai]o*ie_nkokbp*£

_ki+]`k+.,,3+,4+`]p]oanre_ao+iap]`]p]tihjo9dppl6++sss*s/*knc+.,,1+=pki: 8pephapula9patp:Oqllheano8+pepha:

8è:dppl6++hk_]hdkop+Jknpdsej`@]p]Oanre_a+Jknpdsej`*or_+Oqllheano8+è: 8ql`]pà:.,,4),5)-3P..6-.6-0V8+ql`]pà:

8hejgnah9oahbpepha9Oqllheanodnab9Oqllheano+:

8ajpnu:

8è:dppl6++hk_]hdkop+Jknpdsej`@]p]Oanre_a+Jknpdsej`*or_+Oqllheano$-%8+è: 8pephapula9patp:8+pepha:

8ql`]pà:.,,4),5)-3P..6-.6-0V8+ql`]pà:

8]qpdkn:

8j]ia+:

8+]qpdkn:

8hejgnah9aèppepha9Oqllheanodnab9Oqllheano$-%+:

8hejgnah9dppl6++o_dai]o*ie_nkokbp*_ki+]`k+.,,3+,4+`]p]oanre_ao£

+nah]pà+Lnk`q_popula9]llhe_]pekj+]pki'tih7pula9baà£

pepha9Lnk`q_podnab9Oqllheano$-%+Lnk`q_po+:

8_]packnupani9JknpdsejÌkàh*Oqllheano£

o_daia9dppl6++o_dai]o*ie_nkokbp*_ki+]£

`k+.,,3+,4+`]p]oanre_ao+o_daia+:

8_kjpajppula9]llhe_]pekj+tih:

8i6lnklanpeao:

8`6=``naoo:05Ceh^anpOp*-8+`6=``naoo:

8`6?epu:H=8+`6?epu:

8`6?kil]juJ]ia:Atkpe_Hemqeò8+`6?kil]juJ]ia:

8`6?kjp]_pJ]ia:?d]nhkppa?kklan8+`6?kjp]_pJ]ia:

8`6?kjp]_pPepha:Lqn_d]oejcI]j]can8+`6?kjp]_pPepha:

8`6?kqjpnu:QG8+`6?kqjpnu:

8`6B]ti6jqhh9pnqa+:

8`6DkiaL]cai6jqhh9pnqa+:

8`6Ldkja:$-3-%111)....8+`6Ldkja:

8`6Lkop]h?kà:A?-0O@8+`6Lkop]h?kà:

8`6Nacekji6jqhh9pnqa+:

8`6OqllheanE@i6pula9Aì*Ejp/.:-8+`6OqllheanE@:

8+i6lnklanpeao:

C H A P T E R 2 N A D D R E S S I N G R E S T F U L A D O . N E T D A T A S E R V I C E S

**43**

8+_kjpajp:

8+ajpnu:

8ajpnu:

8è:dppl6++hk_]hdkop+Jknpdsej`@]p]Oanre_a+Jknpdsej`*or_+Oqllheano$.%8+è: 8pephapula9patp:8+pepha:

8ql`]pà:.,,4),5)-3P..6-.6-0V8+ql`]pà:

8]qpdkn:

8j]ia+:

8+]qpdkn:

8hejgnah9aèppepha9Oqllheanodnab9Oqllheano$.%+:

8hejgnah9dppl6++o_dai]o*ie_nkokbp*_ki+]`k+.,,3+,4+`]p]oanre_ao£

+nah]pà+Lnk`q_popula9]llhe_]pekj+]pki'tih7pula9baà£

pepha9Lnk`q_podnab9Oqllheano$.%+Lnk`q_po+:

8_]packnupani9JknpdsejÌkàh*Oqllheanoo_daia9£

dppl6++o_dai]o*ie_nkokbp*_ki+]`k+.,,3+,4+`]p]oanre_ao+o_daia+: 8_kjpajppula9]llhe_]pekj+tih:

8i6lnklanpeao:

8`6=``naoo:L*K*>kt345/08+`6=``naoo:

8`6?epu:JasKnha]jo8+`6?epu:

8`6?kil]juJ]ia:JasKnha]jo?]fqj@ahecdpo8+`6?kil]juJ]ia:

8`6?kjp]_pJ]ia:Odahhau>qnga8+`6?kjp]_pJ]ia:

8`6?kjp]_pPepha:Knàn=ìejeopn]pkn8+`6?kjp]_pPepha:

8`6?kqjpnu:QO=8+`6?kqjpnu:

8`6B]ti6jqhh9pnqa+:

8`6DkiaL]ca:?=FQJ*DPI8+`6DkiaL]ca:

8`6Ldkja:$-,,%111)04..8+`6Ldkja:

8`6Lkop]h?kà:3,--38+`6Lkop]h?kà:

8`6Nacekj:H=8+`6Nacekj:

8`6OqllheanE@i6pula9Aì*Ejp/.:.8+`6OqllheanE@:

8+i6lnklanpeao:

8+_kjpajp:

8+ajpnu:

8ajpnu:

***

8+ajpnu:

8+baà:

Query 3: Querying a Single Entity Response

To construct a query that will navigate to one of the entities within the entity set shown in the last example, you need to add the entity key to the end of the URL query. If you aren’t sure what the entity key is, you can get it from the 8è: node. Using the last example, two suppliers are returned that contain a URL in the 8è: node of dppl6++***+Oqllheano$-% and dppl6++***+

Oqllheano$.%. This basically means that the suppliers’ IDs are 1 and 2\. If you were to enter dppl6++hk_]hdkop+Jknpdsej`@]p]Oanre_a+Jknpdsej`*or_+Oqllheano$-% as the URL, this would return just supplier 1\. Also, notice that the 8baà: node has now been removed from the output, due to the fact that this is a single item, not a feed of items. This is shown in Listing 2-5.

**44**

C H A P T E R 2 N A D D R E S S I N G R E S T F U L A D O . N E T D A T A S E R V I C E S

**Listing 2-5.** *Returning a Single Entity*

8;tihranoekj9-*,aj_kèjc9Ïqpb)4Ïop]j`]hkja9uao;:

8ajpnutih6^]oa9dppl6++hk_]hdkop+Jknpdsej`@]p]Oanre_a+Jknpdsej`*or_£

+tihjo6`9dppl6++o_dai]o*ie_nkokbp*_ki+]`k+.,,3+,4+`]p]oanre_aotihj£

o6i9dppl6++o_dai]o*ie_nkokbp*£

_ki+]`k+.,,3+,4+`]p]oanre_ao+iap]`]p]tihjo9dppl6++sss*s/*knc+.,,1+=pki: 8è:dppl6++hk_]hdkop+Jknpdsej`@]p]Oanre_a+Jknpdsej`*or_+Oqllheano$-%8+è: 8pephapula9patp:8+pepha:

8ql`]pà:.,,4),5)-3P..6-16.1V8+ql`]pà:

8]qpdkn:

8j]ia+:

8+]qpdkn:

8hejgnah9aèppepha9Oqllheanodnab9Oqllheano$-%+:

8hejgnah9dppl6++o_dai]o*ie_nkokbp*_ki+]`k+.,,3+,4+`]p]oanre_ao£

+nah]pà+Lnk`q_popula9]llhe_]pekj+]pki'tih7pula9baàpepha9Lnk`q_po£

dnab9Oqllheano$-%+Lnk`q_po+:

8_]packnupani9JknpdsejÌkàh*Oqllheano£

o_daia9dppl6++o_dai]o*ie_nkokbp*_ki+]`k£

+.,,3+,4+`]p]oanre_ao+o_daia+:

8_kjpajppula9]llhe_]pekj+tih:

8i6lnklanpeao:

8`6=``naoo:05Ceh^anpOp*-8+`6=``naoo:

8`6?epu:H=8+`6?epu:

8`6?kil]juJ]ia:Atkpe_Hemqeò8+`6?kil]juJ]ia:

8`6?kjp]_pJ]ia:?d]nhkppa?kklan8+`6?kjp]_pJ]ia:

8`6?kjp]_pPepha:Lqn_d]oejcI]j]can8+`6?kjp]_pPepha:

8`6?kqjpnu:QG8+`6?kqjpnu:

8`6B]ti6jqhh9pnqa+:

8`6DkiaL]cai6jqhh9pnqa+:

8`6Ldkja:$-3-%111)....8+`6Ldkja:

8`6Lkop]h?kà:A?-0O@8+`6Lkop]h?kà:

8`6Nacekji6jqhh9pnqa+:

8`6OqllheanE@i6pula9Aì*Ejp/.:-8+`6OqllheanE@:

8+i6lnklanpeao:

8+_kjpajp:

8+ajpnu:

Query 4: Navigating a Relationship

Data services are normally built upon a relational database that contains links between tables.

In data services, these links are represented as navigation properties that can be added to a URL to navigate to a child of an entity. In the last example, notice there is a 8hejgnah9**

pepha9Lnk`q_podnab9Oqllheano$-%+Lnk`q_po+: node in the output. This node is the link to products that the supplier owns in a one-to- many relationship. To navigate to the products for this supplier, simply append this dnab attribute to the URL dppl6++hk_]hdkop+

Jknpdsej`@]p]Oanre_a+Jknpdsej`*or_+Oqllheano$-%+Lnk`q_po. ThisISSHOWNIN,ISTING

C H A P T E R 2 N A D D R E S S I N G R E S T F U L A D O . N E T D A T A S E R V I C E S

**45**

**Listing 2-6.** *Returning Related Entities*

8;tihranoekj9-*,aj_kèjc9Ïqpb)4Ïop]j`]hkja9uao;:

8baàtih6^]oa9dppl6++hk_]hdkop+Jknpdsej`@]p]Oanre_a+Jknpdsej`*or_+tihj£

o6`9dppl6++o_dai]o*ie_nkokbp*_ki+]`k+.,,3+,4+`]p]oanre_aotihj£

o6i9dppl6++o_dai]o*ie_nkokbp*_ki+]`k+.,,3+,4+`]p]oanre_ao+iap]`]p]tihj£

o9dppl6++sss*s/*knc+.,,1+=pki:

8pephapula9patp:Lnk`q_po8+pepha:

8è:dppl6++hk_]hdkop+Jknpdsej`@]p]Oanre_a+Jknpdsej`*or_+Oqllheano$-%+Lnk`q_po8+è: 8ql`]pà:.,,4),5)-3P..605604V8+ql`]pà:

8hejgnah9oahbpepha9Lnk`q_podnab9Lnk`q_po+:

8ajpnu:

8è:dppl6++hk_]hdkop+Jknpdsej`@]p]Oanre_a+Jknpdsej`*or_+Lnk`q_po$-%8+è: 8pephapula9patp:8+pepha:

8ql`]pà:.,,4),5)-3P..605604V8+ql`]pà:

8]qpdkn:

8j]ia+:

8+]qpdkn:

8hejgnah9aèppepha9Lnk`q_podnab9Lnk`q_po$-%+:

8hejgnah9dppl6++o_dai]o*ie_nkokbp*_ki+]`k+.,,3+,4+`]p]oanre_ao£

+nah]pà+?]packneaopula9]llhe_]pekj+]pki'tih7pula9ajpnupepha9?]packneao£

dnab9Lnk`q_po$-%+?]packneao+:

8hejgnah9dppl6++o_dai]o*ie_nkokbp*_ki+]`k+.,,3+,4+`]p]oanre_ao+nah]pà£

+Knàn[@ap]ehopula9]llhe_]pekj+]pki'tih7pula9baà£

pepha9Knàn[@ap]ehodnab9Lnk`q_po$-%+Knàn[@ap]eho+:

8hejgnah9dppl6++o_dai]o*ie_nkokbp*_ki+]`k+.,,3+,4+`]p]oanre_ao+nah]pà£

+Oqllheanopula9]llhe_]pekj+]pki'tih7pula9ajpnupepha9Oqllheano£

dnab9Lnk`q_po$-%+Oqllheano+:

8_]packnupani9JknpdsejÌkàh*Lnk`q_po£

o_daia9dppl6++o_dai]o*ie_nkokbp*_ki+]`£

k+.,,3+,4+`]p]oanre_ao+o_daia+:

8_kjpajppula9]llhe_]pekj+tih:

8i6lnklanpeao:

8`6@eo_kjpejqaì6pula9Aì*>kkha]j:b]hoa8+`6@eo_kjpejqà:

8`6Lnk`q_pE@i6pula9Aì*Ejp/.:-8+`6Lnk`q_pE@:

8`6Lnk`q_pJ]ia:?d]e8+`6Lnk`q_pJ]ia:

8`6Mq]jpepuLanQjep:-,^ktaot.,^]co8+`6Mq]jpepuLanQjep:

8`6NaknànHarahi6pula9Aì*Ejp-2:-,8+`6NaknànHarah:

8`6QjepLne_ai6pula9Aì*@a_ei]h:-4*,,,,8+`6QjepLne_a:

8`6QjepoEjOpk_gi6pula9Aì*Ejp-2:/58+`6QjepoEjOpk_g:

8`6QjepoKjKnàni6pula9Aì*Ejp-2:,8+`6QjepoKjKnàn:

8+i6lnklanpeao:

8+_kjpajp:

8+ajpnu:

8ajpnu:

8è:dppl6++hk_]hdkop+Jknpdsej`@]p]Oanre_a+Jknpdsej`*or_+Lnk`q_po$.%8+è: 8pephapula9patp:8+pepha:

8ql`]pà:.,,4),5)-3P..605604V8+ql`]pà:

**46**

C H A P T E R 2 N A D D R E S S I N G R E S T F U L A D O . N E T D A T A S E R V I C E S

8]qpdkn:

8j]ia+:

8+]qpdkn:

8hejgnah9aèppepha9Lnk`q_podnab9Lnk`q_po$.%+:

8hejgnah9dppl6++o_dai]o*ie_nkokbp*_ki+]`k+.,,3+,4+`]p]oanre_ao+nah]pà£

+?]packneaopula9]llhe_]pekj+]pki'tih7pula9ajpnupepha9?]packneao£

dnab9Lnk`q_po$.%+?]packneao+:

8hejgnah9dppl6++o_dai]o*ie_nkokbp*_ki+]`k+.,,3+,4+`]p]oanre_ao+nah]pà£

+Knàn[@ap]ehopula9]llhe_]pekj+]pki'tih7pula9baà£

pepha9Knàn[@ap]ehodnab9Lnk`q_po$.%+Knàn[@ap]eho+:

8hejgnah9dppl6++o_dai]o*ie_nkokbp*_ki+]`k+.,,3+,4+`]p]oanre_ao+nah]pà£

+Oqllheanopula9]llhe_]pekj+]pki'tih7pula9ajpnupepha9Oqllheano£

dnab9Lnk`q_po$.%+Oqllheano+:

8_]packnupani9JknpdsejÌkàh*Lnk`q_po£

o_daia9dppl6++o_dai]o*ie_nkokbp*_ki+]`£

k+.,,3+,4+`]p]oanre_ao+o_daia+:

8_kjpajppula9]llhe_]pekj+tih:

8i6lnklanpeao:

8`6@eo_kjpejqaì6pula9Aì*>kkha]j:b]hoa8+`6@eo_kjpejqà:

8`6Lnk`q_pE@i6pula9Aì*Ejp/.:.8+`6Lnk`q_pE@:

8`6Lnk`q_pJ]ia:?d]jc8+`6Lnk`q_pJ]ia:

8`6Mq]jpepuLanQjep:.0)-.kv^kpphao8+`6Mq]jpepuLanQjep:

8`6NaknànHarahi6pula9Aì*Ejp-2:.18+`6NaknànHarah:

8`6QjepLne_ai6pula9Aì*@a_ei]h:-5*,,,,8+`6QjepLne_a:

8`6QjepoEjOpk_gi6pula9Aì*Ejp-2:-38+`6QjepoEjOpk_g:

8`6QjepoKjKnàni6pula9Aì*Ejp-2:0,8+`6QjepoKjKnàn:

8+i6lnklanpeao:

8+_kjpajp:

8+ajpnu:

8ajpnu:

***

8+ajpnu:

8+baà:

**Addressing Data**

Addressing data in an application has typically been time consuming, due to the amount of code that would need to be written to expose each of the entities in the business tier and also the logic required to interact with one or more data objects within each entity. To enable this interaction, the data tier would then need to expose a CRUD interface that must be hooked INTOANUMBEROF31,BASEDOPERATIONSAGAINSTTHEDATASOURCE4HEWORKWOULDNTNECESSARY

end there, because you would also need extra code to shape how these business entities are linked to other entities (e.g., customers and orders). Generally, it was difficult to navigate entities without adding a lot of code or by using concepts such as ADO.NET data sets to provide this capability. Additionally, there were challenges concerning how large these entities should be when exposed, so concepts such as shallow and deep loading of entities were introduced.

C H A P T E R 2 N A D D R E S S I N G R E S T F U L A D O . N E T D A T A S E R V I C E S

**47**

Over time, the amount of code has been reduced by implementing software concepts such as generics and tools such as CodeSmith that can be used to autogenerate ready- made tiers. The main issue with how business tiers were written is that they weren’t uniform because everyone has a slightly different way of representing their particular business object to the outside world.

ADO.NET Data Services counters this problem by implementing an addressing scheme that uses URLs to locate data. URLs are specifically constructed so they promote a set of uniform and predicable patterns. The result is that you can address every piece of information in your system, and given the URL, you can also instantly understand exactly what part of the data is going to be returned as part of this request. This standard interface is achieved by modeling ADO.NET

Data Services upon the EDM specification. The EDM specification is used by applications built upon the Entity Framework and provides definitions of how data is organized in entities and associations and how entities are logically grouped together. This model is defined by using an XML- based language called the Conceptual Schema Definition Language. Actually, due to ADO.NET Data Services being built on the Entity Framework, the ADO.NET Data Services team decided to reuse CSDL to describe their interfaces; an overview of the structure is shown in Figure 2-9\. This forms the basis of the EDM elements that are exposed by data services.

Schema Namespace

Entity Container

FunctionImport

. . .

Entity Type

Entity Type

Entity Type

Entity Key

Entity Key

Entity Key

. . . ... ...

Property

Pro per ty

Prop

er ty

. . .

... ...

Navigation Property

Navigation Property

Na viga tion P r o p e r ty

. . .

... ...

AssocationSet

. . .

**Figure 2-9.** *Conceptual Schema Description Language overview*

**48**

C H A P T E R 2 N A D D R E S S I N G R E S T F U L A D O . N E T D A T A S E R V I C E S

To understand the EDM specification is to understand ADO.NET Data Services, so we’ll explain briefly the key aspects of this specification and how this is implemented in ADO.NET

Data Services. The EDM/ADO.NET Data Services components are outlined in Table 2-3.

**Table 2-3.** *ADO.NET Data Services/EDM Components* **ADO.NET Data Services**

**Terminology**

**EDM Terminology**

**Overview**

Resource type

Entity type

Domain-specific data type.

Resource key

Entity key

+EYPROPERTIESOFTHERESOURCE

Resource property

Entity property

Unique name and type of a property defined on

an entity type. In EDM, this is a simple type.

Resource complex type

Complex type

Grouping of simple type properties.

Resource container

Entity container

Scope of the entity sets and association sets that

are defined.

Resource set

Entity set

A logical group of entity types.

Resource navigation

Navigation property

The ends of a relationship between two entities.

property

Resource association set

Association set

A logical group of relationship definitions be-

tween entity types.

Resource namespace

Schema namespace

Namespace that contains entity types and com-

plex types.

N**Note** As you can see in Table 2-3, ADO.NET Data Services terminology and EDM terminology are slightly different, but the concepts they encompass are fundamentally the same. EDM terminology will be used throughout the book, as these terms are more familiar to developers.

**Entities (Resources)**

Entity Data Model entities are defined as entity types for objects such as ?qopkiano, Knàno, Oqllheano, and so on. The entity type contains three main elements: name, properties, and key. Properties can be type agonistic or primitive types that are defined as either simple type or complex type. EDM simple types are defined from well- known abstract concepts such as integers, numbers, and strings. Simple type properties have their own definition of types that map onto CLR primitive types; a subset of these types is shown in Table 2-4\. The EDM has no internal properties for these types and instead uses the semantics of the hosting type system.

This allows clients that are not using the ADO.NET Data Services client library to interoperate with a data service.

C H A P T E R 2 N A D D R E S S I N G R E S T F U L A D O . N E T D A T A S E R V I C E S

**49**

**Table 2-4.** *EDM Properties to CLR Types*

**EDM Type**

**CLR Type**

Aì*>kkha]j

>kkh

Aì*@]paPeia

@]paPeia

Aì*@kq^ha

@kq^ha

Aì*Ejp/.

Ejp/.

Aì*Opnejc

Opnejc

A complex type is a grouping of properties that are either simple type properties or property types that point to other defined complex types. It is used to implement a property that has internal properties of its own. The internal structure of the complex type is similar to that of an entity type except it doesn’t have a key property. A special type of property is the navigation property, which is a simple type property that defines the relationships of an entity type.

Listing 2-7 shows an entity type, ?qopkian, that uses three types of properties. The J]ia property is a simple type, =``naoo is a complex type, and Knàno is a navigation property.

**Listing 2-7.** *Entity Type Definition*

8AjpepuPulaJ]ia9?qopkian:

8Gau:

8LnklanpuNabJ]ia9?qopkianE@+:

8+Gau:

8LnklanpuJ]ia9J]iaPula9Aì*Opnejc+:

8LnklanpuJ]ia9=``naooPula9Oahb*=``naoo+:

8J]rec]pekjLnklanpuJ]ia9Knàno

Nah]pekjodel9JknpdsejÌkàh*BG[Knàno[?qopkiano

BnkiNkha9?qopkianoPkNkha9Knàno+:

8+AjpepuPula:

8?kilhatPulaJ]ia9=``naoo:

8LnklanpuJ]ia9Opnaap=``naooPula9Aì*Opnejc+:

8LnklanpuJ]ia9?epuPula9Aì*Opnejc+:

8LnklanpuJ]ia9?kqjpnuPula9Aì*Opnejc+:

8+?kilhatPula:

The entity types that are part of the same service are grouped together into entity sets.

Entity sets that are part of the data service are displayed when you directly navigate to the data service’s URL in the browser (e.g., +Jknpdsej`*or_) as follows:

**50**

C H A P T E R 2 N A D D R E S S I N G R E S T F U L A D O . N E T D A T A S E R V I C E S

8oanre_a:

8skngol]_a:

8_khha_pekjdnab9?qopkiano:

8]pki6pepha:?qopkiano8+]pki6pepha:

8+_khha_pekj:

8_khha_pekjdnab9Oqllheano:

8]pki6pepha:?qopkiano8+]pki6pepha:

8+_khha_pekj:

***

8+skngol]_a:

8+oanre_a:

If you were to append +Jknpdsej`*or_+?qopkiano to the URL in the browser, you would receive a <feed> of <entry>. A <feed> is essentially a collection of entity types. Each <entry> of the <feed> is a unique instance of an entity (entity type) for that collection.

**Entity Keys (Resource Keys)**

The entity key has an important role to play in ADO.NET Data Services as it is used to identify individual entity instances. In fact, in order for data services to operate with an entity, a key has to be defined. Entity keys are very similar to database keys as they can be made up of individual properties or composite keys containing one or more properties. There are a couple of restrictions on how entity keys can be defined:

s -USTBENONNULLABLEIMMUTABLESIMPLETYPEPROPERTIESSUCHASopnejc, ejpacan, and so forth.

s -USTUNIQUELYIDENTIFYANINDIVIDUALINSTANCEOFARESOURCEWITHINARESOURCESET

If the data service is surfaced from the Entity Framework, by default the keys that are defined on the database model are taken as the data service keys. When a data service is created using CLR types, the entity key must be decorated on the entity type class definition; this can be achieved by either explicitly defining the entity key(s) or having it surfaced implicitly by naming a property so it is recognized as an identity column. There are three ways to identify the entity keys on a class in order of precedence:

**1.** Specify a W@]p]Oanre_aGauY attribute on the class and specify exactly which property/

properties form the key, for example:

W@]p]Oanre_aGau$?kil]juJ]ia%Y

Lq^he__h]ooOqllheano**

**2.** If the type has a property named 8pulaj]ia:E@ (case- sensitive), this property becomes the key for the type.

**3.** If the type has a property named ID (case- sensitive), this property becomes the key for the type.

To return a single entity instance, the entity key is added in parentheses to the URL; for example, +Jknpdsej`*or_+?qopkiano$#=HBGE#% would return the first customer record from the Northwind database, the infamous Alfreds Futterkiste. An example of the entity key defined on the ?qopkiano table is shown here:

C H A P T E R 2 N A D D R E S S I N G R E S T F U L A D O . N E T D A T A S E R V I C E S

**51**

8AjpepuPulaJ]ia9?qopkiano:

8Gau:

8LnklanpuNabJ]ia9?qopkianE@+:

8+Gau:

***

Now that you are able to return a specific entity, you can access the properties of that entity by appending the name of the property to the end of the URL. For example,

+Jknpdsej`*or_+?qopkiano$#=HBGE#%+?kil]juJ]ia would return the company name for the

=HBGE customer.

**Entity Associations (Resource Navigations)**

Relationships are logical connections between entities and are defined by associations, which outline the end points of the relationship and its multiplicity. An association has the following features:

s **Multiplicity**: Association end elements can be 0.. *n* and the cardinality of either end may vary.

s **Nonexclusive**: An entity type can appear in multiple associations.

s **Direction**: Associations are bidirectional and can be navigated from either end.

An example of a relationship could be a customer who has one-to- many orders (1 to *n*).

An entity type contains navigation properties that point to the association that defines this relationship, as shown here:

8AjpepuPulaJ]ia9?qopkiano:

***

8J]rec]pekjLnklanpuJ]ia9Knàno

Nah]pekjodel9JknpdsejÌkàh*BG[Knàno[?qopkiano

BnkiNkha9?qopkianoPkNkha9Knàno+:

***

8+AjpepuPula:

8=ook_e]pekjJ]ia9BG[Knàno[?qopkiano:

8Aj`Nkha9?qopkianoPula9JknpdsejÌkàh*?qopkiano£

Iqhpelhe_epu9,**-+:

8Aj`Nkha9KnànoPula9JknpdsejÌkàh*Knàno£

Iqhpelhe_epu9&+:

8+=ook_e]pekj:

The multiplicity attribute is an important part of the relationship as it defines the cardinality. In the example, the ?qopkiano multiplicity is ,**-, which means zero or one, and Knàno is &, which means many. As outlined previously, a relationship can be navigated from either end, which means this could be many-to- one or one-to- many. The complete multiplication options available are as follows:

,**-: Zero or one entity

-: Exactly one entity only

&: Zero or more entities

**52**

C H A P T E R 2 N A D D R E S S I N G R E S T F U L A D O . N E T D A T A S E R V I C E S

In the “Trying the New Data Service” section, recall that when individual entities are returned in the Atom format, relationships are shown as <link> elements that point to the other entities that entity is associated to. The concept of the entity key defined earlier makes traversal these relationships simple. As an example, if you wanted to retrieve a <feed> of the orders for the =HBGE customer, you could use +Jknpdsej`*or_+?qopkiano$#=HBGE#%+Knàno.

If you were interested in a certain disputed order, you could just append the order number in parentheses at the end of the URL, for example, +Jknpdsej`*or_+?qopkiano$#=HBGE#%+Knàno $-,20/%. The traversal of relationships can be as deep as the Entity Data Model that has been defined.

ADO.NET Data Services provides the ability to interact with relationships directly by enabling the return of URL links from an entity. These URL links can then be used in HTTP

DELETE and PUT operations to add, update, and remove relationships from the entity.

To return the URL for a relationship of an entity, the keyword hejgo is used in the URL to return the relationship. For example, if you wanted to return the Knàn[@ap]eho that are associated with +Jknpdsej`*or_+Knàno$-,20/%, you could specify +Jknpdsej`*or_+Knàno $-,.04%+ hejgo+Knàn[@ap]eho, which would return three links for each of the Knàn[@ap]eho that are associated. The payload will only include the information for the association; other ENTITYPROPERTIESARENOTINCLUDEDASSHOWNIN,ISTING

**Listing 2-8.** *Order Details Entity $Links*

8hejgotihjo9dppl6++o_dai]o*ie_nkokbp*_ki+]`k+.,,3+,4+`]p]oanre_ao: 8qne:dppl6++dkop+JknpdsejÒanre_a

+Jknpdsej`*or_+Knàn[@ap]eho$KnànE@9-,.04(Lnk`q_pE@9--%8+qne: 8qne:dppl6++dkop+JknpdsejÒanre_a

+Jknpdsej`*or_+Knàn[@ap]eho$KnànE@9-,.04(Lnk`q_pE@90.%8+qne: 8qne:dppl6++dkop+JknpdsejÒanre_a

+Jknpdsej`*or_+Knàn[@ap]eho$KnànE@9-,.04(Lnk`q_pE@93.%8+qne: 8+hejgo:

If you want to change one of the associations between Knàn and Knàn[@ap]eho, all that would be required is to send a HTTP DELETE request along with the URL link 8qne:dppl6++

dkop+JknpdsejÒanre_a+Jknpdsej`*or_+Knàn[@ap]eho$KnànE@9-,.04(Lnk`q_pE@9--%8+qne:; no request body would need to be specified in this request.

**Service Description**

In traditional SOAP- based RPC web services, the Web Services Description Language (WSDL) is the de facto standard method of how to explain your service to interested parties. WSDL

defines an XML- based grammar for describing network services as a set of endpoints, which are SOAP endpoints. The operations and messages are described abstractly, which provides a level of extensibility.

In the RESTful world, there is no equivalent to WSDL. Advocates of the REST programming model are working together to create this standard. The name that they have used for the body of this work is the Web Application Description Language (WADL). The idea is that WADL would provide a simpler alternative to WSDL for use with XML/HTTP web sites. The WADL file is described using a combination of textual description and XML. It essentially

C H A P T E R 2 N A D D R E S S I N G R E S T F U L A D O . N E T D A T A S E R V I C E S

**53**

provides an XML vocabulary that is machine readable, which client applications can then consume and use to generate proxies to interface with the service. The file outlines the complete XML vocabulary that is used in the service. It also supports URL templates and the HTTP methods that are used and tells the client which HTTP header to employ when making a request. WADL can also list the data representation formats that are supported, the format of the XML representation that might be exchanged, as well as the HTTP fault codes that may be expected.

N**Note** Dr. Marc Hadley, of Sun Microsystems, is the primary author of the WADL standard.

At the time of writing, the WADL format hasn’t been adopted by the industry and also isn’t rich enough to accommodate ADO.NET Data Services, so Microsoft decided to create its own standard. To retrieve the metadata from a data service, the iap]`]p] query string operator needs to be appended to the base service (i.e., +Jknpdsej`*or_+ iap]`]p]). The CSDL file that is generated can be used to create the client proxy layer and is used by the @]p]Or_Qpeh to autogenerate this proxy layer. The CSDL describes the entity container, entity sets, entity type, associations, and function import. A cut- down version of the metadata for the Northwind service is shown in Listing 2-9.

**Listing 2-9.** *Example Metadata*

8aìt6@]p]Oanre_ao:

8O_dai]J]iaol]_a9JknpdsejÌkàh***:

8Ajpepu?kjp]ejanJ]ia9JknpdsejÀjpepeao:

8Bqj_pekjEilknpJ]ia9Oqllheano>u?kqjpnu

AjpepuOap9Oqllheano

NapqnjPula9?khha_pekj$JknpdsejÌkàh*Oqllheano%

i6DpplIapdk`9CAP:

8L]n]iapanJ]ia9_kqjpnuPula9Aì*OpnejcIkà9Ej+:

8+Bqj_pekjEilknp:

8AjpepuOapJ]ia9?]packneao

AjpepuPula9JknpdsejÌkàh*?]packneao+:

8=ook_e]pekjOap:

***

8+=ook_e]pekjOap:

8AjpepuPulaJ]ia9?]packneao:

8Gau:

8LnklanpuNabJ]ia9?]packnuE@+:

8+Gau:

8LnklanpuJ]ia9?]packnuE@Pula9Aì*Ejp/.Jqhh]^ha9b]hoa+:

8LnklanpuJ]ia9?]packnuJ]iaPula9Aì*Opnejc

Jqhh]^ha9b]hoaI]tHajcpd9-1Qje_kà9pnqa

BetàHajcpd9b]hoa+:

**54**

C H A P T E R 2 N A D D R E S S I N G R E S T F U L A D O . N E T D A T A S E R V I C E S

8Lnklanpu:

***

8+Lnklanpu:

8+AjpepuPula:

8+AjpepuOap:

8+Ajpepu?kjp]ejan:

8+O_dai]:

8+aìt6@]p]Oanre_ao:

**Data Representations**

Whenever you exchange data, a particular representation is used: this can be a flat file representation, an XML representation, feed data, and so on. Typically, the same piece of information can be represented variously for different applications or usage scenarios. ADO.NET Data Services supports the notation of multiple data representations of the same data and even on the same server based upon the needs of the client. Instead of reinventing a new set of data representations for the data, ADO.NET Data Services keeps within web standards and reuses what is currently available. The best representation depends on the application using a particular data service and its runtime environment. For example, AJAX- based applications that run inside web browsers may find the JavaScript Object Notation (JSON) format is the easiest to use because JSON can be consumed as JavaScript objects. Client applications that are written in an environment with a built- in XML parser would use the Atom format. As mentioned previously, the different formats supported in this release are Atom and JSON.

The mechanism used to represent the format sent to the server is the HTTP Content- Type header. The default mechanism to control the format is returned by the system through the HTTP Accept header. Listing 2-10 presents an example of a typical HTTP GET request showing these headers.

**Listing 2-10.** *Example HTTP GET Request Header* CAP+Jknpdsej`*or_+Lnk`q_po

Qoan)=cajp6Ie_nkokbp=@K*JAP@]p]Oanre_ao

?kjpajp)Pula6]llhe_]pekj+]pki'tih

=__alp6]llhe_]pekj+]pki'tih

Dkop6]`kjap)`]p])lk_

Table 2-5 lists the data representations that are supported in this release along with their typical clients and HTTP headers.

**Table 2-5.** *Supported Data Representations*

**Data Representation**

**Content Type**

**Typical Clients**

JSON

application/json

ASP.NET, AJAX, Silverlight

Atom

APPLICATIONATOMXML

.NET Clients, Silverlight, ASP.NET mashups

C H A P T E R 2 N A D D R E S S I N G R E S T F U L A D O . N E T D A T A S E R V I C E S

**55**

N**Tip** In the current version of ADO.NET Data Services, there isn’t a feature to switch between representations, as this is set by the client when making the request. A workaround is to not to use the data service client assemblies and just manually set the HTTP Accept headers in code as shown here: Sa^Namqaopnamqaop9Sa^Namqaop*?na]pa$@]p]Oanre_aoQnh%7

++FOKJ

namqaop*Da]ànoW=__alpY9]llhe_]pekj+fokj7

++=pki

namqaop*Da]ànoW=__alpY9]llhe_]pekj+]pki'tih7

**Formulating Queries**

The URL provides a uniform way of addressing data and can be used to retrieve data shapes from data services that can be navigated by their keys and the links that form their relationships. Following is the format of the URL in data services (note that the brackets—WY—indicate optional components):

dppl6++dkop+8oanre_a:W+8AjpepuOap:YW$8AjpepuGau:%YW+8J]rec]pekjLnklanpu: W$8AjpepuGau:%+***YYYW; atl]j`Y"W; behpanY"W; knàn^uY"W; pklY"W; ogelY

In most user interfaces, you need to be able to present this data to the user using various options. ADO.NET Data Services provides presentation options that enable you to cut down the lines of code required on the client to manipulate this data. This can be achieved by specifying additional query options parameters in the URL. These parameters are similar to query string parameters in normal web pages, and they can be used as presentation options to page, FILTERSORTANDEXPANDDATAONTHESERVERASSHOWNIN4ABLE

**Table 2-6.** *Query Operations*

**Function**

**Operation**

**Overview**

Sorting

knàn^u

This operation allows sorting of multiple columns in ascending or descending order by defined data type (e.g., `]pa, ejpacan, or opnejc).

Paging

ogel, pkl

Paging is achieved with a combination of both query operations ogel and pkl.

Expanding

atl]j`

This operation is used to expand the data that is returned from the data service. This is achieved by passing one or more entity set names into the URL; for example, you could return a ?qopkian along with its Knàno in one server round- trip.

Filtering

behpan

Filtering of data can be achieved using greater than, less than, and equal to syntax as well as an extensive list of query expressions.

Let’s take a closer look at each of these query operations.

**56**

C H A P T E R 2 N A D D R E S S I N G R E S T F U L A D O . N E T D A T A S E R V I C E S

**Sorting Data**

This operation is used to order data returned by the data service. The data is by default returned in ascending order according to the key that has been established on the entity. In most cases this is sufficient because client- side code can be used at the presentation layer to display data differently. However, there are situations when data needs to be ordered on the server. Take the Northwind Knàno entity as an example: suppose you want to retrieve Knàno by Odel?kqjpnu sorted in alphabetical order. To achieve this you could use the URL

+Jknpdsej`*or_+Knàno; knàn^u9Odel?kqjpnu. If these results are required in reverse order, the ào_ keyword can be placed at the end of the query string. The knàn^u query operator also accepts a comma- delimited list of conditions so that you can build a sort clause that contains more than one column, for example, +Jknpdsej`*or_+Knàno; knàn^u9Odel?kqjpnu ào_(?epuào_.

Syntax:

8oanre_a:+8AjpepuOap:W$8AjpepuGau:%YW+8J]rec]pekjLnklanpu: W$8AjpepuGau:%+***YYY; knàn^u9lnklanpuÈWào_x]o_Y(W**Y

Examples to try:

**Sort customers in alphabetical order by city:**

+Jknpdsej`*or_+?qopkiano; knàn^u9?epu

**Sort customers in reverse alphabetical order by city:**

+Jknpdsej`*or_+?qopkiano; knàn^u9?epuào_

**Sort customers in ascending order by country, and then descending by city:**

+Jknpdsej`*or_+?qopkiano; knàn^u9?kqjpnu(?epuào_

**Page Operations**

Due to the massive amounts of data stored in most real- world systems, paging of some sort has to be implemented. In ADO.NET Data Services, this is achieved with two query string operators: ogel and pkl. The ogel operator provides the ability to skip a certain number of items and then get all the items after that. If you were to request +Jknpdsej`*or_+

?qopkiano; ogel9-,, you would not receive the first ten items from the Customers entity set, but you would get all the items after that. When the ogel operator is specified, this is performed on the default sort order of the data, so if the data needs to be skipped in a different sort order, the knàn^u query string operator needs to be added to the query (e.g., +Jknpdsej`*

or_+?qopkiano; knàn^u9?epuào_" ogel9-,).

N**Note** The ogel query operator only makes sense when used with sorted data and should be used with the knàn^u parameter. If the knàn^u parameter is omitted, ADO.NET Data Services uses the primary key for the entity set to order the data before using the ogel option.

C H A P T E R 2 N A D D R E S S I N G R E S T F U L A D O . N E T D A T A S E R V I C E S

**57**

The pkl operator works by only returning a limited number of rows from a data source.

For example, if you want to just return the top ten customers from a query, you could use

+Jknpdsej`*or_+?qopkiano; pkl9-,. Similar to the ogel operator, this works in combination with the default sort order based upon the entity key; so if you wanted to retrieve the bottom set of results, the data needs to be sorted into descending order by the key or by another a property of the entity set (e.g., +Jknpdsej`*or_+?qopkiano; knàn^u9?epuào_" pkl9-,).

The ogel and pkl and knàn^u parameters are used together to handle paging requirements. If you want to page through customers ten at a time, you could use +Jknpdsej`*or_+

?qopkiano; pkl9-, for the first page, +?qopkiano; ogel9-, pkl9-, for the second page, and so on. When using query string parameters, keep in mind that multiple parameters can be added together separated by an ampersand (").

Syntax:

8oanre_a:+8AjpepuOap:W$8AjpepuGau:%YW+8J]rec]pekjLnklanpu: W$8AjpepuGau:%+***YYY; ogel9ejpacan" pkl9ejpacan

Examples to try:

**Return the top five sales orders with the highest total due:**

+Knàno; knàn^u9Pkp]h@qa" pkl91

**Return the fourth page, in a ten- row page:**

+?qopkiano; ogel9/," pkl9-,

N**Tip** Paging in ADO.NET Data Services is a pretty straight forward. The only limitation is the ability to determine the total number of records that are available. This can be achieved by implementing a service operator to return a scalar value containing the total number of rows for a certain query.

**Expanding Related Data**

When querying data, related data is returned in the form of <link> elements for Atom and

[@abannà for the JSON format. These links by default are not populated with data and are great for situations when you are not certain you require this data. There are two ways to load this data: lazy loading and eager loading. **Lazy loading** is performed from the client and is demonstrated in Chapter 3. **Eager loading**, which is performed by a query string operator, enables you to retrieve all related data in one hit instead of going back to the server. This is useful when you want to return a customer and their related orders to populate a screen.

To use the atl]jòperator in the query string, you must specify the relationship property that you want to be automatically retrieved. For example, you could use the following URL to return the

=HGBE customer and related orders: +Jknpdsej`*or_+?qopkiano$#=HBGE#%; atl]j`9Knàno. This would return the content in Atom feed format as shown in Listing 2-11 and JSON format as shown in Listing 2-12.

**58**

C H A P T E R 2 N A D D R E S S I N G R E S T F U L A D O . N E T D A T A S E R V I C E S

**Listing 2-11.** *Expanded Orders for ALKFI in Atom Format* 8ajpnu:

8hejgdnab9?qopkiano$#=HBGE#%+Knàno:

8i6ejheja:

8baà:

8ajpnu:

8hejgnah9aèppepha9Knànodnab9Knàno$-,20/%+:

8hejgnah9***+Knàn[@ap]ehopepha9Knàn[@ap]eho

dnab9Knàno$-,20/%+Knàn[@ap]eho+:

8_kjpajppula9]llhe_]pekj+tih:

8i6lnklanpeao:

8`6Bnaecdpi6pula9Aì*@a_ei]h:.5*02,,8+`6Bnaecdp:

8`6Knàn@]pai6pula9Aì*@]paPeia:

-553),4).1P,,6,,6,,8+`6Knàn@]pa:

8`6KnànE@i6pula9Aì*Ejp/.:-,20/8+`6KnànE@:

8`6Namqenà@]pai6pula9Aì*@]paPeia:

-553),5)..P,,6,,6,,8+`6Namqenà@]pa:

8`6Odel=``naoo:K^anaOpn*138+`6Odel=``naoo:

8`6Odel?epu:>anhej8+`6Odel?epu:

8`6Odel?kqjpnu:Cani]ju8+`6Odel?kqjpnu:

8`6OdelJ]ia:=hbnaòBqppangeopa8+`6OdelJ]ia:

8`6Odellà@]pai6pula9Aì*@]paPeia:

-553),5),.P,,6,,6,,8+`6Odellà@]pa:

8`6OdelLkop]h?kà:-..,58+`6OdelLkop]h?kà:

8`6OdelNacekji6jqhh9pnqa+:

8+i6lnklanpeao:

8+_kjpajp:

8+ajpnu:

***

8ajpnu:

8hejgnah9aèppepha9Knànodnab9Knàno$-,25.%+:

8hejgnah9***+Knàn[@ap]ehopepha9Knàn[@ap]eho

dnab9Knàno$-,25.%+Knàn[@ap]eho+:

8_kjpajppula9]llhe_]pekj+tih:

8i6lnklanpeao:

8`6Bnaecdpi6pula9Aì*@a_ei]h:2-*,.,,8+`6Bnaecdp:

8`6Knàn@]pai6pula9Aì*@]paPeia:

-553)-,),/P,,6,,6,,8+`6Knàn@]pa:

8`6KnànE@i6pula9Aì*Ejp/.:-,25.8+`6KnànE@:

8`6Namqenà@]pai6pula9Aì*@]paPeia:

-553)-,)/-P,,6,,6,,8+`6Namqenà@]pa:

8`6Odel=``naoo:K^anaOpn*138+`6Odel=``naoo:

8`6Odel?epu:>anhej8+`6Odel?epu:

8`6Odel?kqjpnu:Cani]ju8+`6Odel?kqjpnu:

8`6OdelJ]ia:=hbnà#oBqppangeopa8+`6OdelJ]ia:

C H A P T E R 2 N A D D R E S S I N G R E S T F U L A D O . N E T D A T A S E R V I C E S

**59**

8`6Odellà@]pai6pula9Aì*@]paPeia:

-553)-,)-/P,,6,,6,,8+`6Odellà@]pa:

8`6OdelLkop]h?kà:-..,58+`6OdelLkop]h?kà:

8`6OdelNacekji6jqhh9pnqa+:

8+i6lnklanpeao:

8+_kjpajp:

8+ajpnu:

8_kjpajppula9]llhe_]pekj+tih:

8i6lnklanpeao:

8`6?qopkianE@:=HBGE8+`6?qopkianE@:

8`6?kil]juJ]ia:=hbnaòBqppangeopa8+`6?kil]juJ]ia:

8`6?kjp]_pJ]ia:I]ne]=jàno8+`6?kjp]_pJ]ia:

8`6?kjp]_pPepha:O]haoNalnaoajp]pera8+`6?kjp]_pPepha:

8`6=``naoo:K^anaOpn*138+`6=``naoo:

***

8+i6lnklanpeao:

8+_kjpajp:

8+ajpnu:

8+baà:

8+i6ejheja:

8+hejg:

8+ajpnu:

**Listing 2-12.** *Expanded Orders for ALKFI in JSON format* w

`6w

[[iap]`]p]6

w

qne6dppl6++hk_]hdkop6--/-£

+Jknpdsej`*or_+?qopkiano$X#£

=HBGEX#%(

pula6JknpdsejÌkàh*?qopkiano

y(

=``naoo6K^anaOpn*13(

?epu6>anhej(

?kil]juJ]ia6=hbnaòBqppangeopa(

?kjp]_pJ]ia6I]ne]=jàno(

?kjp]_pPepha6O]haoNalnaoajp]pera(

?kqjpnu6Cani]ju(

?qopkianE@6=HBGE(

B]t6Î,/,),,32101Ï(

Ldkja6Î,/,),,30/.-Ï(

Lkop]h?kà6-..,5(

**60**

C H A P T E R 2 N A D D R E S S I N G R E S T F U L A D O . N E T D A T A S E R V I C E S

Nacekj6jqhh(

Knàno6W

w

[[iap]`]p]6

w

qne6dppl6++hk_]hdkop6--/-£

+Jknpdsej`*or_+Knàno$-,20/%(

pula6JknpdsejÌkàh*Knàno

y(

Bnaecdp6.5*02,,(

Knàn@]pa6X+@]pa$43.023.,,,,,%X+(

KnànE@6-,20/(

Namqenà@]pa6X+@]pa$4304420,,,,,%X+(

Odel=``naoo6K^anaOpn*13(

Odel?epu6>anhej(

Odel?kqjpnu6Cani]ju(

OdelJ]ia6=hbnaòBqppangeopa(

Odellà@]pa6X+@]pa$43/-140,,,,,%X+(

OdelLkop]h?kà6-..,5(

OdelNacekj6jqhh(***

y(

w

[[iap]`]p]6

w

qne6dppl6++hk_]hdkop6--/-£

+Jknpdsej`*or_+Knàno$-,25.%(

pula6JknpdsejÌkàh*Knàno

y(

Bnaecdp62-*,.,,(

Knàn@]pa6X+@]pa$4314/24,,,,,%X+(

KnànE@6-,25.(

Namqenà@]pa6X+@]pa$434.12,,,,,,%X+(

Odel=``naoo6K^anaOpn*13(

Odel?epu6>anhej(

Odel?kqjpnu6Cani]ju(

OdelJ]ia6=hbnàX#oBqppangeopa(

Odellà@]pa6X+@]pa$4323,,4,,,,,%X+(

OdelLkop]h?kà6-..,5(

OdelNacekj6jqhh(

***

y(

w

***

y

y

y

C H A P T E R 2 N A D D R E S S I N G R E S T F U L A D O . N E T D A T A S E R V I C E S

**61**

The expanded orders for the customer have been successfully returned in a single hit to the service, but notice the Atom feed still has empty <link> elements. If you want to expand multiple related entities, you pass in a comma- delimited list of relationships to include; for example, to get the orders and their details plus the customer’s demographics, you would use

+?qopkiano$#=HBGE#%; atl]j`9Knàno+Knàn[@ap]eho(?qopkian@aikcn]lde_o. Notice the Knàno+Knàn[@ap]eho parameter: this allows you to return both the order and the order details INASINGLEROUNDTRIP

It isn’t always a good idea to allow clients to have the flexibility to perform this type of deep navigation. ADO.NET Data Services accommodates this concern by restricting the number of expand segments that can be specified and the depth of relationships that can be traversed on the service. This is configured in the Ejepe]hevaOanre_a$% method by the I]tAtl]j`?kqjp and I]tAtl]j`@alpd properties, respectively, on the E@]p]Oanre_a?kjbecqn]pekj object. To demonstrate this, add two lines to the Ejepe]hevaOanre_a$% method and set the properties I]tAtl]j`?kqjp and I]tAtl]j`@alpd to .. Now try URL +Jknpdsej`*or_+Knàno $-,.04%;atl]j`9Knàn[@ap]eho+Lnk`q_po(?qopkiano. You will now receive an HTTP 400 Bad Request exception from the server. This is because the number of segments that ADO.NET

Data Services has determined for this request is three, as it separately counts each segment of the relationship Knàn[@ap]eho+Lnk`q_po.

Syntax:

8oanre_a:+8AjpepuOap:W$8AjpepuGau:%YW+8J]rec]pekjLnklanpu: W$8AjpepuGau:%+***YYY; atl]j`9lnklanpuèW+**YW(lnklanpuèW+**YY

Examples to try:

**Return the customer with related sales orders and employees information:**

+?qopkiano$#=HBGE#%; atl]j`9Knàno(Knàno+Ailhkuaao

**Return the orders with related employees information and related shipper information:**

+Knàno$-,.04%; atl]j`9Ailhkuaao(Odellano

N**Tip** If the I]tAtl]j`?kqjp and I]tAtl]j`@alpd properties are set on a service, they will apply to all URLs that are queried on the service. There is currently no ability to restrict this to certain relationships or entity sets. If a restriction on certain entity sets is required, you need to create separate data services.

**Filtering**

You are now able to retrieve entities and their related data as well as page and order them.

The next step is to restrict the amount of data that is returned by filtering out the unwanted data. There are two methods to filter data that is returned. The first way is to specify an entity key against the entity sets; this would simply return a single specific entity (e.g., +Jknpdsej`*

or_+?qopkiano$#=HGBE#%). However, if you want to return multiple entities based upon a query, this final query operator allows you to further filter out the data that you don’t require.

For example, you may want to filter suppliers for a country or orders within a date range. The behpan query string operator is used to meet these types of requests and can accept various

**62**

C H A P T E R 2 N A D D R E S S I N G R E S T F U L A D O . N E T D A T A S E R V I C E S

combinations of operators and functions to handle the criteria. It can be used to filter data within an entity or even traverse the relationships of that entity to apply this filter. The behpan operator uses a simple expression language that can also be employed in the knàn^u query string operator. The expression language is specified using a vast range of operators and functions against properties of an entity and ADO.NET Data Services data type literals. A **data type** **literal** could be a string that is enclosed in quotes, dates that are specified in a certain format, NUMBERSWITHA&LITERALTOREPRESENTAFLOATANDSOON,ETSSEEHOWLITERALSANDPROPERTIES

work in an expression with a quick example. If you want to return just the customers in London for the Northwind service, you would use the following filter expression:

+Jknpdsej`*or_+?qopkiano; behpan9?epuamHkj`kj

If we break this down into the expressions components, this would be

+Jknpdsej`*or_+?qopkiano;

behpan98AjpepuLnklanpu:8Hkce_]hKlan]pkn:8OpnejcHepan]h:

This is a simple example of an expression, but it demonstrates something important in that expressions need to use the correct syntax and case in order to work. This is because a key component of the ADO.NET Data Services engine is essentially string interpretation of URLs. The engine is not forgiving, and even logical operators such as the equals sign (9) must be specified as am or the expression will stop at the second 9\. The other interesting part of the preceding example is the data type string literal Hkj`kj, which is enclosed in single quotes.

The quotes indicate to data services that what they enclose is a string. Literals become more important when they are used against different types and must be specified with the correct literal syntax in order for an expression to operate as intended. In fact, to enable all data services types to be recognized, each type has a literal representation. Table 2-7 shows a subset of these types with a URL example of how they can be used in a filter expression.

**Table 2-7.** *Data Type Literals*

**Literal**

**EDM Type**

**CLR Type**

**URL Example**

jqhh

jqhh

jqhh

+Jknpdsej`*or_+?qopkiano

; behpan9Nacekjjajqhh

pnqa | b]hoa

Aì*>kkha]j

>kkh

+Jknpdsej`*or_+Lnk`q_po

; behpan9@eo_kjpejqaàmpnqà]papeia#uuuu)ii)``P

Aì*@]paPeia

@]paPeia

+Jknpdsej`*or_+Lnk`q_po

dd6iiW6ooW*bbbbbbY#

; behpan9Knàn@]pacp

`]papeiaÑ-552),-),-#

#W,)5Y'#

Aì*Ejp/.

Ejp/.

+Jknpdsej`*or_+Knàn[@ap]eho

; behpan9Mq]jpepucp-,

#_d]n&#

Aì*Opnejc

Opnejc

+Jknpdsej`*or_+?qopkiano

; behpan9?epuam#>anhej#

The operators, functions, and type promotion options that can be used in a filter expres-SIONARESHOWNIN4ABLE *.* These options are case sensitive and must be specified in the correct case as shown.

C H A P T E R 2 N A D D R E S S I N G R E S T F U L A D O . N E T D A T A S E R V I C E S

**63**

**Table 2-8.** *Filter Criteria Options*

**Category**

**Type**

**Parameter**

**Description**

Logical

Operators

am

Equal to

ja

Not equal to

cp

Greater than

cpam

Greater than or equal to

hp

Less than

hpam

Less than or equal to

]j`

Logical “and” operator

kn

Logical “or” operator

jkp

Logical “not” operator

Arithmetic

Operators

]`Àddition of two numeric values

oq^

Subtraction of two numeric values

iqh

Multiplication of two numeric values

èr

Division of two numeric values

ik`

Modulo of two numeric values

Grouping

Operators

$%

Precedence grouping

String

Functions

oq^opnejckb

Specified string argument l- is contained

within string argument l,

ajòsepd

String argument ends with

op]nposepd

String argument starts with

hajcpd

Length of string

ejàtkb

Position of string argument

ejoanp

Insert string at specified position

naikra

Remove string from specified position

nalh]_a

Replace string based on search criteria

pkhksan

Convert string to lowercase

pkqllan

Convert string to uppercase

pnei

Trim string argument

_kj_]p

Concatenate string

Date

Functions

oa_kj`

Second portion of date

iejqpa

Minute portion of date

dkqn

Hour portion of datè]u

Day portion of date

ikjpd

Month portion of date

ua]n

Year portion of date

Math

Functions

nkqj`

Round-up value

bhkkn

Floor of value

_aehejc

Ceiling of value

Type promotion

Type

EoKb

Check whether the type is of a certain type

?]op

Cast a type into another type

**64**

C H A P T E R 2 N A D D R E S S I N G R E S T F U L A D O . N E T D A T A S E R V I C E S

N**Note** Due to a limitation of how relationships are traversed with +, aggregate functions such as oqi, iej, i]t, ]rc, and _kqjp are not allowed in this release of ADO.NET Data Services. Additionally, EoJqhh and

?k]hao_a are not allowed; instead, these expressions are supported using the jqhh literal. Bitwise operators are also not supported.

)FYOUSCAN4ABLEYOUWILLREALIZETHATFILTEREXPRESSIONSAREMOSTLYSELFEXPLANATORYAND

map to regular programming concepts. In a similar vein, when programming you often want to group together multiple expressions to form complex logical statements. This is also possible using filter expressions that group multiple operators together using parentheses. These are then executed in a defined operator precedence: ]``, oq^, èr, iqh, ik`, and finally $%.

Syntax:

8oanre_a:+8AjpepuOap:W$8AjpepuGau:%YW+8J]rec]pekjLnklanpu: W$8AjpepuGau:%+***YYY; behpan9WBehpanAtlnaooekjY

Examples to try:

**Return customers in London:**

+Jknpdsej`*or_+?qopkiano; behpan9?epuam#Hkj`kj#

**Retrieve customer orders for 1997 using greater and less than:**

+Jknpdsej`*or_+Knàno; behpan9$Knàn@]pacpamÐ-553),-),-Ñ%

]j`$Knàn@]pahpÐ-554),-),-Ñ%

**Retrieve customer orders for 1997 using year portion of date:**

+Jknpdsej`*or_+Knàno; behpan9$ua]n$Knàn@]pa%am-553%

**Retrieve customers who lived in UK and have a postal code (ZIP code) that contains WA:**

+Jknpdsej`*or_+?qopkiano; behpan9$?kqjpnuam#QG#%

]j`$oq^opnejckb$Lkop]h?kà(#S=#%%

**Hosting Data Services**

When developing data services, typically you will perform all development on your local machine using the Visual Studio Web Development Server. In a production environment, YOUWILLNEEDTODEPLOYTHEDATASERVICETO))3TOENABLEITTOBEACCESSEDOVERTHE)NTERNET

To ensure that the server works in IIS, you will need to set the database permissions for any DATASOURCETHATTHEDATASERVICEWORKSON)FYOUREUSING31,ROLESTHISWILLTYPICALLYBETHE

DATABASEREADERANDWRITERROLESONTHETABLES-OST31,DATABASEADMINISTRATORSWILLNOT

allow direct permissions on tables, so it is good practice to use the mapping functionality in the Entity Framework to use views and stored procedures with data services instead of the

![Image 13](index-72_1.jpg)

C H A P T E R 2 N A D D R E S S I N G R E S T F U L A D O . N E T D A T A S E R V I C E S

**65**

TABLESDIRECTLY4HISWILLGIVETHEABILITYTOCREATEASEPARATE31,DATABASEROLETHATCANTHENBE

granted permissions to only the views and stored procedures and not the underlying tables.

In addition you will also need to configure IIS to allow additional HTTP to pass through, because by default IIS will not allow HTTP verbs DELETE, PUT, and MERGE. The reason is that this would be a security risk, as you are effectively giving the ability to delete or replace items directly on the server. To get this security issue past web administrators, you will need to sit them down and go through the architecture of ADO.NET Data Services and why allowing these verbs will actually give them better visibility on resources that are being accessed within the Internet. Also, tell them that these verbs will only be granted to the ADO.NET Data Services virtual directory, which will provide a level of isolation.

**EXERCISE 2- 3: HOSTING A DATA SERVICE IN IIS**

This exercise outlines how to host the Northwind data service in IIS 6.0\. The key purpose of this exercise is to demonstrate that you must change the default IIS behavior for web sites by allowing HTTP verbs DELETE, PUT, and MERGE to put the service into production. This exercise assumes that IIS 6.0 has been installed on your local development machine. If it hasn’t been installed, please refer to Microsoft MSDN documentation on how to install IIS on your local machine.

**1.** Open the Visual Studio 2008 Northwind Web Site project that was created in Exercise 2- 1.

**2.** Create a new virtual directory to host the data service: in Solution Explorer, right- click the Northwind project and select Properties from the context menu. Click the Web tab and change the Visual Studio development server to the local IIS server. Click Create Visual Directory, which will put the service into IIS, as shown in Figure 2-10.

**Figure 2-10.** *Creating a new virtual directory* **3.** Modify the *or_ application extension to allow the additional HTTP verbs to be used by first going to the Start Menu and selecting Administration Tools ¢ Internet Information Services (IIS) Manager to open IIS 6.0.

Expand the (local) server node, expand the Web Sites node, and then expand Default Web Site. Right- click the NorthwindDataService virtual directory and select Properties. The Virtual Directory Properties dialog will appear. From this dialog, click the Configuration button located on the Virtual Directory tab. The Application Configuration dialog will appear. Scroll down the application extensions to locate the *or_ extension (if the

*or_ extension doesn’t exist, follow step 4 to create it). Click edit, and add the DELETE, PUT, and MERGE

verbs to this dialog, as shown in Figure 2-11\. Check the Script Engine option is enabled and click OK.

![Image 14](index-73_1.jpg)

**66**

C H A P T E R 2 N A D D R E S S I N G R E S T F U L A D O . N E T D A T A S E R V I C E S

**Figure 2-11.** *Allowing HTTP DELETE, PUT, and MERGE*

**4.** If the *or_ extension doesn’t exist, it needs to be created by clicking the Add button in the Application Configuration dialog. Enter **c:\windows\microsoft.net\framework\v2.0.50727\aspnet_isapi.dll** in the Executable text box, and enter **.svc** in the Extension text box. In the Verbs area, set the Limit to option to DELETE, PUT, GET, HEAD, POST, DEBUG, and MERGE. Check that the Script Engine option is enabled and click OK.

N**Note** If you need to run the data service in debug mode from Visual Studio 2008, you will need to ensure that the virtual directory has anonymous switched off and Windows Authentication switched on. To do this, open IIS 6.0 and navigate to the NorthwindDataService virtual directory. Right- click and select Properties.

Select the Directory Security tab and click Edit. Uncheck the Enable anonymous access option and check the Integrated Windows authentication option.

C H A P T E R 2 N A D D R E S S I N G R E S T F U L A D O . N E T D A T A S E R V I C E S

**67**

**Surfacing Custom Data Sources Using CLR Classes**

If we need to access a data source that is something other than a supported database, we must create a CLR class that interacts with this source and then returns a collection of objects that support the EMqanu]^ha8P: interface. Examples of these custom sources are s #USTOM.%4COLLECTION

s %XCELSPREADSHEET

s 8-,DOCUMENT

s #USTOMDATABASE

In the following exercise, we’ll walk you through the steps to set up a custom data source.

**EXERCISE 2- 4: CREATING A .NET CLR DATA SOURCE**

In this exercise you’ll create a custom data source. To start, you need to create a new Visual Studio 2008 Web Site project called CustomDataSource.

**1.** In Visual Studio 2008, create a new C# ASP.NET Web Site project by selecting File ¢ New ¢ Project. Select the ASP.NET Web Site Visual Studio project template and enter CustomDataSource as the project name.

Next you need to create the data source that you want to expose. The data source will contain collection of entities that represent inductees to the Rock and Roll Hall of Fame. First you must create a CLR class that represents the inductee entity by following this step:

**2.** In your new project, create a new class called Ej`q_paa by right- clicking the Web Site project in Solution Explorer and selecting Add New Item. Select the class template from the Visual Studio templates dialog and name the class **Inductee**. A prompt will appear suggesting to place the class in the =ll?kà folder’ click Yes.

**3.** Overwrite the code in the Ej`q_paa class by using the code in Listing 2-13.

**Listing 2-13.** *Inductee Class*

qoejcOuopai7

qoejcOuopai*?khha_pekjo*Cajane_7

qoejcOuopai*Hejm7

qoejcOuopai*Sa^7

qoejcOuopai*@]p]*Oanre_ao*?kiikj7

lq^he__h]ooEj`q_paa

w

lq^he_opnejcJ]iawcap7oap7y

lq^he_^kkhCnkqlwcap7oap7y

lq^he_ejpUa]nEj`q_pàwcap7oap7y

y

**68**

C H A P T E R 2 N A D D R E S S I N G R E S T F U L A D O . N E T D A T A S E R V I C E S

Whenever you manually create classes in ADO.NET Data Services, you need to back up each of these with a static method that is used to populate a collection of entities. The primary reason for this is that there isn’t a way of accessing the query expression that is being used by the caller. Therefore, there is no way to determine exactly which entities are required.

**4.** Use the static method in Listing 2-14 to populate a collection of inductees.

**Listing 2-14.** *Populate Inductee’s static Method* lq^he_op]pe_Heop8Ej`q_paa:I]gaEj`q_paaHeop$%

w

napqnj$jasHeop8Ej`q_paa:$%

w

jasEj`q_paa$%

w

J]ia9NkhhejcOpkjao(

Cnkql9b]hoa(

Ua]nEj`q_pà9-55,(

y(

jasEj`q_paa$%

w

J]ia9>a]phao(

Cnkql9b]hoa(

Ua]nEj`q_pà9-542(

y

y%7

y

To return a query a list of entities that is surfaced to the data service, you must create a class that contains an EMqanu]^ha8P: property for each entity exposed.

**5.** Create the new class by right- clicking the Web Site project in Solution Explorer and selecting Add New Item.

Select the class template from the Visual Studio template dialog and name the class **DataModel**.

**6.** Overwrite the code in the @]p]Ikàh class by using the code in Listing 2-15.

**Listing 2-15.** *DataModel Class*

qoejcOuopai7

qoejcOuopai*?khha_pekjo*Cajane_7

qoejcOuopai*Hejm7

qoejcOuopai*Sa^7

qoejcOuopai*@]p]*Oanre_ao7

lq^he__h]ooIu@]p]Ikàh

w

op]pe_Heop8Ej`q_paa:ej`q_paa7

C H A P T E R 2 N A D D R E S S I N G R E S T F U L A D O . N E T D A T A S E R V I C E S

**69**

op]pe_Iu@]p]Ikàh$%

w

ej`q_paa9Ej`q_paa*I]gaEj`q_paaHeop$%7

y

lq^he_EMqanu]^ha8Ej`q_paa:Ej`q_paao

w

cap

w

napqnjej`q_paa*=oMqanu]^ha$%7

y

y

y

Now you’ll create the data service that will query our new data source. The data source will use the Iu@]p]Ikàh class as the @]p]Oanre_a8P: class that is exposed.

**7.** Create the data service by right- clicking the Web Site project in Solution Explorer and selecting Add New Item. Select the ADO.NET Data Service template from the Visual Studio template dialog and name it **CustomSource**.

**8.** Navigate to the ?qopkiOkqn_a*_o file and overwrite the +&PK@K6lqpukqn`]p]okqn_a_h]oo j]iadana&+ with Iu@]p]Ikàh.

**9.** The data service only supports the EMqanu]^ha8P: interface. Add this rule to the Ejepe]hevaOanre_a method on the data service using the following code:

_kjbec*OapAjpepuOap=__aooNqha$&(AjpepuOapNecdpo*=hhNa]`%7

You must add the references to the ADO.NET Data Services assemblies that will be used in this project.

**10.** Create the references by right- clicking the Web Site project in Solution Explorer and selecting Add Reference.

Highlight Ouopai*@]p]*Oanre_ao, Ouopai*@]p]*Oanre_ao*?kiikj, and Ouopai*@]p]*Oanre_ao*

@aoecj in the .NET tab in the Add Reference dialog, and then click OK.

Now that you have created the class, data model, and the data service, you should just be able to press Ctrl+F5

and modify the sa^*_kjbec to run it. When you do this you will notice that a request error is returned from the browser. The reason for this error is because you need to make sure that entity instance that is returned from the service is uniquely addressable. This is achieved by adding the @]p]Oanre_aGauWY attribute to your Ej`q_paa class. This attribute points to one or more properties that make up a unique instance.

**11.** Open up the Ej`q_paa class and add the W@]p]Oanre_aGau$J]ia%Y attribute at the top of the Ej`q_paa class as shown in Listing 2-17.

**Listing 2-17.** *Updated Inductee Class*

qoejcOuopai7

qoejcOuopai*?khha_pekjo*Cajane_7

qoejcOuopai*Hejm7

qoejcOuopai*Sa^7

qoejcOuopai*@]p]*Oanre_ao*?kiikj7

**70**

C H A P T E R 2 N A D D R E S S I N G R E S T F U L A D O . N E T D A T A S E R V I C E S

W@]p]Oanre_aGau$J]ia%Y

lq^he__h]ooEj`q_paa

w

***

y

If you now test the service again, similar to the Northwind service, you will be presented the service home page that lists the entities that appear on the service. The service is pretty boring because only one entity set is exposed.

**Summary**

Microsoft conceived the ADO.NET Data Services project in the summer of 2007 and christened it Astoria, named after the cloudiest region of the States. The reason why Microsoft chose this name is unclear, as at the time the company didn’t have a database cloud solution (at least not ONETHATWEKNEWOF 7ENOWKNOWTHATTHISHASCHANGEDWITH-ICROSOFTS31,3ERVER$ATA 3ERVICES33$3 OFFERINGORWHATWELIKETOCALLHOSTED31,3ERVERWHICHWILLCHALLENGEOTHER

hosted data solutions such as Amazon S3 and Google Base. ADO.NET Data Services will be at the core of SSDS.

ADO.NET Data Services is unique in many ways and was the first technology to employ a transparent design approach within Microsoft. This essentially means that all design decisions were made public, and active feedback helped shape how the services would ultimately be shipped. This process was very successful, and it has been announced that the next version of Astoria and the Entity Framework will use this approach.

This chapter gave a rundown of some of the many features of ADO.NET Data Services with code examples. The platform is a combination of a runtime and a RESTful addressable interface through which its services are exposed. A data service can be queried from many different environments using different APIs and has extensive support for traditional .NET, Silverlight, and AJAX clients. We will demonstrate how to use ADO.NET Data Services with these clients in the following chapters.

C H A P T E R 3

ADO.NET Data Services

Development

**I**n the last chapter we focused on providing an introduction to how to query data services.

However, you probably want to have more than just querying capabilities for your service.

ADO.NET Data Services provides support to enable Create, Update, and Delete (CUD) operations. Also, often complex data services require business logic to be executed against resources. Instead of writing this logic directly into the underlying data source, developers can transfer this to the ADO.NET Data Services layer, which is then executed whenever a CUD operation is performed. This can be used to restrict data that is exposed by the service and to ensure data integrity.

Business logic is achieved by intercepting queries and updates before execution is made against the underlying data source. RESTful interfaces are always conceptually very easy to understand, but often there are cases where a query or update doesn’t map directly to the resource. In these cases it is often easier to write a functional call; to rapidly achieve this goal, Microsoft provides service operations that are similar to traditional RPC calls.

The following topics will be discussed in this chapter:

s **ADO.NET Data Services assemblies**: *We provide a list of the WCF 3.5 assemblies that make up ADO.NET Data Services and how they conceptually fit into ADO.NET Data Services.*

 *s **Debugging using Fiddler**: Fiddler is an essential debugging tool that is used to capture HTTP requests and responses to a data service. We provide a quick start guide to using this tool with the Northwind data service you created in the last chapter.

s **Client support**: We show how client support is provided in traditional .NET applications as well as Silverlight- and AJAX- style Rich Interactive Applications (RIAs). The assemblies support a rich set of LINQ features that enable querying, inserting, updating, and deleting against the data source.

s **Scalar values**: *Scalar values can be returned to the client interface by appending a standard query operation to the URL.*

 *s **Data interceptors**: The interception of queries and updates are captured on the server side before the operation is executed against the underlying data source. This allows developers to inject business logic that can then be used to perform validation and security before the request is executed.

**71**

**72**

C H A P T E R 3 N A D O . N E T D A T A S E R V I C E S D E V E L O P M E N T

s **Service operations**: These operations go against a traditional RESTful interface because they allow direct RPC function calls. The primary reason to include these features is that sometimes a RESTful interface just won’t fit the functional requirement.

s **Batching**: Keeping within HTTP 1.1, data services handle batching by using multipart MIME types that are processed as batches of requests by the server.

s **Concurrency**: Similar to batching, concurrency support conforms to the HTTP 1.1

standard by using Entity Tags (ETags), which provide a method of performing concurrency on HTTP operations. An ETag is basically a token that is placed in the response header from the web server. This token is then checked for consistency on every update operation.

s **Securing services**: There are four means of using secure services in ADO.NET Data Services: using the host’s built- in authentication model, restricting the resources’ visibility, intercepting data before execution, and service operations.

s **Error handling support**: Error handling in ADO.NET Data Services involves mapping custom exceptions to HTTP status codes that are returned from a data service. We provide best practices on how to surface exceptions from your data services.

**ADO.NET Data Services Assemblies**

The ADO.NET Data Services framework provides the capability to create data- centric services over the Web. The technical features are split into two aspects: server and client.

Recall from Chapter 1 that the key server- side classes @]p]Oanre_a8P:, @]p]Oanre_aDkop, and

@]p]Oanre_aDkopB]_pknu are implemented on top of WCF 3.5, which uses the WCF syndication layer to deliver data through open formats such as JSON and Atom. Due to data services working differently from traditional WCF services, consumers do not need to understand the contracts, addressing, and binding of the service. Clients can just operate with the service using an HTTP assembly that provides the ability to construct HTTP requests to an endpoint.

If this option is chosen, the client would then be put in charge of creating the HTTP request and then converting the result into client- side objects. To simplify this interaction an extensive ADO.NET Data Services client- side assembly can be used. The Ouopai*@]p]*Oanre_ao*?heajp*&

C H A P T E R 3 N A D O . N E T D A T A S E R V I C E S D E V E L O P M E N T

**73**

assembly provides support for clients such as Windows Forms, Windows Presentation Framework, Silverlight, and web sites and allows typed resources to be seamlessly sent and received from a data service. In addition the client- side assembly also has the ability to perform basic LINQ querying against data service resources. Table 3-1 lists the assemblies that make up ADO.NET Data Services.

**Table 3-1.** *ADO.NET Data Services Assemblies*

**Assembly**

**Description**

Ouopai*@]p]*Oanre_ao*&

Contains core assemblies that are used to develop data

services on the server. The key classes are **@]p]Oanre_a8P:**,

**@]p]Oanre_aDkop**, and **@]p]Oanre_aDkopB]_pknu**, which are used to instantiate data services and provide support for URL and data translation.

Ouopai*@]p]*Oanre_ao*?heajp*&

Provides the capability to perform standard query opera-

tions against data services from the client using both URL

and LINQ queries. Maintains client- side representation of the state using the @]p]?kjpatp8P: class.

Ouopai*@]p]*Oanre_ao*?kiikj*&

Provides shared classes that are used on both the cli-

ent and server. The current RTM release has only the

W@]p]Oanre_aGauY attribute class, which is shared.

Ouopai*@]p]*Oanre_ao*@aoecj*&

Contains assemblies that are used by code generation

libraries to create strongly typed classes on clients. The

@]p]Or_Qpeh executable and the Add Service Reference

Wizard use these libraries.

Ouopai*@]p]*Oanre_ao*Ejpanj]h*&

Contains internal classes that are used to implement sup-

port for queries with eager loading of related entities.

Ouo*@]p]*@]p]Oanre_a*&

Provides data service query execution and JSON support in AJAX applications. This assembly is provided on CodePlex

(`]p]oanre_ao*fo and `]p]oanre_ao@a^qc*fo libraries).

A conceptual overview of how these assemblies fit within ADO.NET Data Services is shown in Figure 3-1.

**74**

C H A P T E R 3 N A D O . N E T D A T A S E R V I C E S D E V E L O P M E N T

Browser Client

Windows

AJAX Script

URI Query

ASP.NET Page

Silverlight 2

Form

Manager

Client

Silverlight 2

Add-On

System.Data.

System.Data.

HTTP GET

HTTP GET

Services.Client*

Services.Client*

HTTP + JSON

HTTP + Atom

System.Data.

Services.Client

HTTP + AtomPub

HTTP + AtomPub

HTTP + AtomPub

Future?

WCF 3.5 Syndication Services (Atom/JSON)

ObjectContextServiceProvider

ReflectionServiceProvider

ADO.NET Data Services Runtime

DataService <T>

IQueryable

IQueryable

IQueryable

(IUpdatable)

(IUpdatable)*

Entity Data Model

Other Data

LINQ to SQL

ObjectContext

Sources

DataContext

Canonical

Internet (Cloud)*

Transact-SQL

Command Tree

Data

Data

SQL

Provider-Specific

Managed Client

Database

LEGEND

Data Sources

Data Services

Client Components

* = Optional Elements

**Figure 3-1.** *ADO.NET Data Services conceptual overview*

C H A P T E R 3 N A D O . N E T D A T A S E R V I C E S D E V E L O P M E N T

**75**

N**Note** In the ADO.NET Data Services documentation, you will see the Atom Publishing Protocol (AtomPub) and Atom format mentioned in the same breath. The difference between Atom and AtomPub is that Atom is the format of the data, and AtomPub is the application- level protocol or the rules for interacting with the data.

The AtomPub standard describes the publishing and editing of web resources through HTTP using Atom-formatted representations as documented in the Atom syndication format. The Atom and AtomPub standards were submitted as separate RFCs (Internet protocol standards). RFC 4287 was submitted in December 2005

for the Atom format, and RFC 5023 was submitted in October 2007 for the Atom Publishing Protocol. For further information on these standards, please go to dppl6++sss*nb_)aèpkn*knc+nb_+nb_1,./*ptp or dppl6++sss*nb_)aèpkn*knc+nb_+nb_0.43*pxt.

**Debugging Data Services Using Fiddler**

The query string is the fundamental part of ADO.NET Data Services and the REST programming model. It dictates the shape of the data that is returned and how it is represented. When you first learn how to use ADO.NET Data Services, you may want to test the various permuta-tions and discover how easy it is to manipulate data. To do this you will probably use a browser because you can easily point to a URL and start playing. However, there are limitations on using browsers; for instance, you cannot change the default representations, access to query operations is limited, and you won’t be able to perform PUT, POST, or DELETE operations against the data. To get around these limitations, we’ll introduce a tool that is invaluable in REST programming: Fiddler.

Fiddler, created by Microsoft, is a web debugging proxy that logs all HTTP(S) traffic between your computer and the Internet. It allows you to inspect all HTTP(S) traffic, set breakpoints, and “fiddle” with incoming or outgoing data. Fiddler also includes a powerful event- based scripting subsystem that can be extended using any .NET language. If you’re having issues with your application and not sure if it’s ADO.NET Data Services or something else that’s causing them, then Fiddler is the resource you should turn to; it will capture all the data services’ HTTP traffic between the client application and the server. Additionally, as you will see, Fiddler allows you to test the various concepts in ADO.NET Data Services without having to create a client, so it is helpful when you want to replay test scenarios.

**EXERCISE 3- 1: USING FIDDLER WITH ADO.NET DATA SERVICES**

The steps in this exercise provide details on how to set up Fiddler and then how you can use it to test your data service through HTTP requests.

**1.**

Download Fiddler from dppl6++bè`han.*_ki+bè`han.+ranoekj*]ol.

**2.**

Perform a default installation of the tool.

**3.**

Read the MSDN article on the tool at

dppl6++iòj*ie_nkokbp*_ki+aj)qo+he^n]nu+^^.1,002*]olt

and watch the “getting started” video on the Fiddler web site: dppl6++sss*bè`hanpkkh*_ki+bè`han.

![Image 15](index-83_1.jpg)

**76**

C H A P T E R 3 N A D O . N E T D A T A S E R V I C E S D E V E L O P M E N T

Now that you have Fiddler installed, you can start to do some Fiddling! You’ll start with submitting a simple query string against the Northwind data service and viewing the HTTP result in the Atom format. Then by changing the HTTP headers, you will see how easy it is to change the HTTP result’s data representation to JSON format. Finally, you’ll update a value on a resource returned by the data service.

**Performing an HTTP GET Query in Fiddler**

**1.**

Open the NorthwindDataService Visual Studio 2008 project that you created in the last chapter. The data service should be run using the Visual Studio Development Web Server. To do this, from Solution Explorer right- click NorthwindDataService and select Properties from the context menu. Click the Web tab and ensure that the Visual Studio Web Development Server option is set. Click the Specific port option and enter **1101** in the Specific port text box.

**2.**

Run the Northwind data service by pressing Ctrl+F5 in Visual Studio 2008.

**3.**

Perform an HTTP GET request. Start by opening Fiddler and clicking Request Builder. Select the GET verb from the drop- down list. Specify dppl6++hk_]hdkop6--,-+Jknpdsej`*or_+Lnk`q_po$-% as the HTTP

request URL.

**4.**

Review the HTTP response by clicking the last web session in the left- hand pane. Select the Session Inspector tab and click the TextView tab as shown in Figure 3-2.

**Figure 3-2.** *Fiddler GET request output for /Northwind.svc/Products(1) in Atom format*

![Image 16](index-84_1.jpg)

C H A P T E R 3 N A D O . N E T D A T A S E R V I C E S D E V E L O P M E N T

**77**

**5.**

Change the data representation to the JSON format by clicking Request Builder. Type the HTTP headers **Content- Type: application/json** and **Accept: application/json** into the Request Headers area as shown in Figure 3-3 and click Execute.

**Figure 3-3.** *Modifying content headers in Fiddler* **6.**

Click the Session Inspector tab to review the HTTP response output as shown in Figure 3-4.

![Image 17](index-85_1.jpg)

**78**

C H A P T E R 3 N A D O . N E T D A T A S E R V I C E S D E V E L O P M E N T

**Figure 3-4.** *Fiddler GET request output for /Northwind.svc/Products(1) in JSON format* **Performing an HTTP UPDATE in Fiddler**

**1.**

To perform an update against the Northwind data service, increase the units on order for the first product to 1: in Fiddler, enter the code in Listing 3-1 and into the Request Body area in the Request Builder. Change the HTTP verb to PUT and click Execute.

**Listing 3-1.** *PUT Request*

w

@eo_kjpejqà6b]hoa(

Lnk`q_pE@6-(

Lnk`q_pJ]ia6?d]e(

Mq]jpepuLanQjep6-,^ktaot.,^]co(

NaknànHarah6-,(

QjepLne_a6-4*,,,,(

QjepoEjOpk_g6/5(

QjepoKjKnàn6-

y

C H A P T E R 3 N A D O . N E T D A T A S E R V I C E S D E V E L O P M E N T

**79**

**2.**

This PUT request intentionally fails because of a permission issue in the service. To understand the issue, notice that the HTTP status code returned in Fiddler is HTTP 403 as shown in the left- hand pane. To see the actual JSON HTTP error response returned, click the HTTP 403 session, click the Session Inspector tab, and click the TextView tab to see the output as shown in Listing 3-2.

**Listing 3-2.** *JSON Error Returned*

w

annkn6

w

_kà6(iaoo]ca6w

h]jc6Îaj)QOÏ(r]hqa6Bkn^èàj

yy

y

N**Tip** To understand how ADO.NET Data Services handles errors, please see the “Error Handling Support”

section of this chapter.

**3.**

The error is due to the original data service being set up to only allow read access. To fix this issue, you must give the Northwind data service write permission. Start by opening Jknpdsej`*or_*_o. Navigate to the Ejepe]hevaOanre_a$% method and change OapAjpepuOap=__aooNqha to the AjpepuOapNecdpo*

=hh enum as shown in Listing 3-3.

**Listing 3-3.** *Allowing Full Entity Set Permissions* lq^he_op]pe_rkeÈjepe]hevaOanre_a$E@]p]Oanre_a?kjbecqn]pekj_kjbec%

w

_kjbec*OapAjpepuOap=__aooNqha$&(AjpepuOapNecdpo*=hh%7

***

y

**4.**

Retry the HTTP PUT request in Fiddler. The HTTP response should now be HTTP 204, which indicates the PUT request was successful.

N**Note** If you are running your service using Visual Studio Web Development Server, Fiddler will not capture these requests by default. If the data service is run in IIS, the HTTP requests will be captured by the tool as long as the machine’s host name is used instead of localhost.

**80**

C H A P T E R 3 N A D O . N E T D A T A S E R V I C E S D E V E L O P M E N T

**Client Support**

To start working with a data service, all that is required is the ability to send HTTP requests to an endpoint. This enables interoperability with multiple development platforms such as Java, Ruby, and so forth because all that is required is an HTTP library and the endpoint to retrieve the string- based results. Most development platforms worth their salt will have an HTTP

library to enable this interaction. In .NET this library resides in the Ouopai*Jap assembly, and specifically the DpplSa^Namqaop object can be used. To see how to use the HTTP library, create a simple console application, add a reference to the Ouopai*Jap, Ouopai*EK, and Ouopai*Tih libraries, and copy the code in Listing 3-4 into the main method of the default Lnkcn]i*_o class.

**Listing 3-4.** *Example HTTP GET Request Using the .NET HTTP Library* DpplSa^Namqaopnamqaop9$DpplSa^Namqaop%Sa^Namqaop*?na]pa$

dppl6++hk_]hdkop6--,-+Jknpdsej`*or_+?qopkiano$#=HBGE#%%7

namqaop*Iapdk`9CAP7

DpplSa^Naolkjoanaolkjoa9$DpplSa^Naolkjoa%namqaop*CapNaolkjoa$%7

Opna]iNa]ànna]àn9jasOpna]iNa]àn$naolkjoa*CapNaolkjoaOpna]i$%%7

Tih@k_qiajptihNaoqhp9jasTih@k_qiajp$%7

tihNaoqhp*Hk]`$na]àn%7

naolkjoa*?hkoa$%7

?kjokha*SnepaHeja$tihNaoqhp*KqpanTih%7

?kjokha*Na]`Heja$%7

This code shows how to initialize an DpplSa^Namqaop object and set the HTTP method to GET. Finally, the namqaop*CapNaolkjoa stream is used to read the results into an XML document named tihNaoqhp. The client can then choose to perform XPath querying of the XML

document to retrieve the properties of the request. Obviously, to operate with data services in this way is both time consuming and error prone. To create a richer client experience in .NET

environments, a set of client assemblies are provided that support Silverlight and traditional

.NET clients. Additionally, there is also a third- party CodePlex JavaScript library that enables AJAX support. This third- party library will be discussed in Chapter 5.

The client library assembly Ouopai*@]p]*Oanre_ao*?heajp*&, provided from Microsoft, is for Windows Forms, Windows Presentation Foundation, Silverlight, and web applications.

This assembly has low footprint that enables natural object- based interaction with data services such as traversal of entity associations, for example, a collection of orders for a customer. A limitation of using this assembly is that by default it will only use the Atom format to send and receive requests from a data service; this format cannot be changed. This is the reason why there is a separate library for AJAX applications where the data that is exchanged is minimal.

The two main constructs in this assembly are the @]p]Oanre_a?kjpatp and @]p]Oanre_aMqanu objects. These objects mirror the Entity Framework’s K^fa_p?kjpatp and K^fa_pMqanu types. The

@]p]Oanre_a?kjpatp and @]p]Oanre_aMqanu constructs work with client- side .NET objects that represent the entities that define the data service. These objects can be either manually hand-crafted or generated automatically by one of the tools provided with ADO.NET Data Services.

C H A P T E R 3 N A D O . N E T D A T A S E R V I C E S D E V E L O P M E N T

**81**

When these are defined manually, ADO.NET Data Services allows these objects to be created using Plain Old CLR Types (POCO). This means that the object doesn’t need to contain other attributes or code around the class that is normally required in many client- side proxies. Thus, a simple class as shown in Listing 3-5 could be used. This has advantages because these types are very clean and simple to work with.

**Listing 3-5.** *Plain Old CLR Class*

lq^he__h]oo?qopkian

w

lq^he_ejpE@

w

capw7y

oapw7y

y

lq^he_ejp?kil]juJ]ia

w

capw7y

oapw7y

y

The only class decoration that needs to be considered when using POCO classes is the W@]p]Oanre_aGauY attribute. This attribute is used to mark which property is the identity key, which is required for identity and change management, as discussed next in the “DataServiceContext”

section. Often the W@]p]Oanre_aGauY attribute isn’t always needed because if this attribute isn’t applied, then ADO.NET Data Services will try to imply the key from any property named either 8pulaj]ia:E@ or E@. In the example in Listing 3-5, the ID property would automatically be recognized as the key without having to apply the W@]p]Oanre_aGauY attribute.

**DataServiceContext**

The client library supports identity resolution and optimistic concurrency tracking via the

@]p]Oanre_a?kjpatp object. The @]p]Oanre_a?kjpatp is essentially used to hold state on the client. Even though data services themselves are stateless, this object will be used to store the state of each response, which is required to support change tracking and is achieved by tracking the identity of the entities in the @]p]Oanre_a?kjpatp. To do this the client- side entity classes must be decorated with the W@]p]Oanre_aGauY attribute (if not automatically taken care of by data services as described previously). The key is then used in K^fa_pOp]paI]j]can of the

@]p]Oanre_a?kjpatp to uniquely identify which entities need to be updated or appended to from each data service response. The @]p]Oanre_a?kjpatpIancaKlpekj property has an important role to play in tracking entity changes. This property is used to synchronize the entities that are returned from a data service response to the context. It has four possible options,

=llaj`Kjhu, JkPn]_gejc, Kransnepa?d]jcao, and Lnaoanra?d]jcao, as shown in Table 3-2.

**82**

C H A P T E R 3 N A D O . N E T D A T A S E R V I C E S D E V E L O P M E N T

**Table 3-2.** *Merge Options*

**Member Name**

**Description**

=llaj`Kjhu

Appends only new entities, and does not modify existing entities that were previously fetched. This is the default behavior.

JkPn]_gejc

Does not modify K^fa_pOp]paI]j]can.

Kransnepa?d]jcao

Replaces the current values in the K^fa_pOp]paAjpnu with the values from the store. This will overwrite the changes that have been made locally with data from the server.

Lnaoanra?d]jcao

Replaces the original values without modifying the current values. This is useful for forcing the local values to save successfully after an optimistic concurrency exception.

As an example, if the context was set to =llaj`Kjhu and a request was made to the data service, only new entities that were not already available in the context would be added.

If K^fa_pOp]paI]j]can came across an entity that was already present in the context, then the client’s state for this entity would be preserved. The Kransnepa?d]jcao option is similar to =llaj`Kjhu except that new and existing changes will be automatically overwritten. This is useful when you want a refresh of the object from the server. The Lnaoanra?d]jcao option can be useful when you want to ensure that any unchanged values from a previous call are updated from the server but any other values are left unchanged. To enable tracking of the

@]p]Oanre_a?kjpatp, the IancaKlpekj property on the context must be set to something other than JkPn]_gejc.

**DataServiceQuery**

The @]p]Oanre_aMqanu object is used to query data services using URLs. When requesting data from the server, this object always has to be used in conjunction with the @]p]Oanre_a?kjpatp.

In fact the only way to query data services is to use one of the query methods on the

@]p]Oanre_a?kjpatp object. There are essentially two methods on the @]p]Oanre_a?kjpatp that are used to perform execute synchronous URL queries: ?na]paMqanu8P: and Ata_qpa8P:.

The generic type 8P: that is used in these methods is a local .NET object type that represents one of the entities in the server data model. When the data service query is executed, the

@]p]Oanre_a?kjpatp object services will attempt to serialize the query response from the server into this generic type 8P:. The primary difference between ?na]paMqanu8P: and Ata_qpa8P: is that the Ata_qpa8P: method accepts a full URL to be executed (e.g., +?qopkiano knàn^u9?epu), whereas the ?na]paMqanu8P: method will only accept an entity set name (e.g., +?qopkiano).

Even with this limitation, the ?na]paMqanu8P: method can still be used to construct Ata_qpa8P: type queries. This is achieved by appending multiple =``MqanuKlpekj instances onto the end of the query. Additionally, as shown in Listing 3-7, the ?na]paMqanu8P: method is used extensively in the client- side code output generated by the @]p]Or_Qpeh tool or the Add Service Reference Wizard.

C H A P T E R 3 N A D O . N E T D A T A S E R V I C E S D E V E L O P M E N T

**83**

The code shown in Listing 3-6 demonstrates both of these methods using a query that will return a list of suppliers ordered by country. The difference between the ?na]paMqanu8P: and the Ata_qpa8P: methods is very small as they both establish the @]p]Oanre_a?kjpatp that points to the Northwind data service endpoint. The main difference as discussed is that the

?na]paMqanu8P:iapdkàppends the query options whereas the Ata_qpa8P: method includes these in the URL string. Once the data service query (@]p]Oanre_aMqanu% is executed by either of the two methods, the object services of the @]p]Oanre_a?kjpatp will then serialize the Oqllheano objects from the server into local .NET client types. These entities will be added to the @]p]Oanre_a?kjpatp based upon the default =llaj`Kjhu tracking behavior. This means only new entities that are retrieved will then be appending to the local @]p]Oanre_a?kjpatp.

**Listing 3-6.** *Querying Using URL*

**?na]paMqanu8P:Klpekj**

@]p]Oanre_a?kjpatpoanre_a9jas@]p]Oanre_a?kjpatp$jasQne$dppl6++hk_]hdkop6--,-+

Jknpdsej`*or_%%7

@]p]Oanre_aMqanu8Oqllheano:mqanu9oanre_a*?na]paMqanu8Oqllheano:$+Oqllheano%

*=``MqanuKlpekj$ knàn^u(?kqjpnu%7

**Ata_qpa8P:Klpekj**

@]p]Oanre_a?kjpatpoanre_a9jas@]p]Oanre_a?kjpatp$jasQne$dppl6++hk_]hdkop6--,-+

Jknpdsej`*or_%%7

EAjqian]^ha8Oqllheano:oqllheano9oanre_a*Ata_qpa8Oqllheano: $jasQne$Oqllheano; knàn^u9?kqjpnu(QneGej`*Nah]pera%%7

**Creating Local Client Types**

When the data service grows, the processing of manually creating client types becomes complex and time consuming. To assist developers in generating these client types, ADO.NET

Data Services integrates with the Add Service Reference Wizard in Visual Studio 2008 SP1\. In Exercise 3- 2 you’ll see how to use this wizard to generate the client types. If more control is required on how client types are generated, you would want to use a tool called @]p]Or_Qpeh.

This tool is located in the .NET Framework 3.5 directory, so it can be used from the Visual Studio command prompt. The tool provides the ability to generate client types from either a physical URL of the service or from a Conceptual Schema Definition Language (CSDL) file. In any case the output that is generated is the same as that of the Add Service Reference Wizard.

The tool’s options are shown in Figure 3-5.

![Image 18](index-91_1.jpg)

**84**

C H A P T E R 3 N A D O . N E T D A T A S E R V I C E S D E V E L O P M E N T

**Figure 3-5.** *DataSvcUtil options*

One of two key options of the @]p]Or_Qpeh tool must be specified from the command line: either +ej6 to indicate the input CSDL file, or +qne6 to indicate the URI to the service. Let’s examine the generated output using the command- line tool that will use the physical URL

of our Northwind data service. To do this, first run the Northwind Data Service Visual Studio 2008 project by pressing Ctrl+F5\. Load the Visual Studio 2008 command prompt by selecting Start ¢ Program Files ¢ Visual Studio 2008 ¢ Visual Studio 2008 Command Prompt. Type the following into the command prompt:

@]p]Or_Qpeh+kqp6?6Xkqplqp*_o+qne6dppl6++hk_]hdkop6--,-+Jknpdsej`*or_

This will now generate the client types in the _6Xkqplqp*_o file. If you open up this file, you will notice that the client types such as ?qopkiano and Oqllheano are similar to the POCO class that you created earlier. The main difference is that these types also contain static helper methods that can be used create an instance of an object. If you move focus to the JknpdsejÀjpepeao class, this inherits the @]p]Oanre_a?kjpatp object and has

@]p]Oanre_aMqanu properties for each entity. This means that it’s possible to reference an entity directly from the context without concerning yourself about how to get this entity in the context first, because behind the scenes a @]p]Oanre_aMqanu is automatically executed for you. The JknpdsejÀjpepeao class has also methods for adding entities to the context via an

=``PkWAjpepuY method as shown in Listing 3-7\. These methods and properties provide a richer client experience because these entities can be interacted with using typed names.

C H A P T E R 3 N A D O . N E T D A T A S E R V I C E S D E V E L O P M E N T

**85**

**Listing 3-7.** *Client- Generated Proxy*

lq^he_l]npe]h_h]ooJknpdsejÀjpepeao6

chk^]h66Ouopai*@]p]*Oanre_ao*?heajp*@]p]Oanre_a?kjpatp

w

+++8oqii]nu:

+++Ejepe]heva]jasJknpdsejÀjpepeaok^fa_p*

+++8+oqii]nu:

lq^he_JknpdsejÀjpepeao$chk^]h66Ouopai*Qneoanre_aNkkp%6

^]oa$oanre_aNkkp%

w

***

y

lq^he_Ouopai*@]p]*Oanre_ao*?heajp*@]p]Oanre_aMqanu8?qopkiano:?qopkiano w

cap

w

eb$$pdeo*[?qopkiano99jqhh%%

w

pdeo*?qopkiano9^]oa*?na]paMqanu8?qopkiano:$?qopkiano%7

y

napqnjpdeo*?qopkiano7

y

y

***

lq^he_rkè=``Pk?qopkiano$?qopkiano_qopkiano%

w

^]oa*=``K^fa_p$?qopkiano(_qopkiano%7

y

***

y

If you now return back to the types that have been generated, you will notice in the RTM version of data services that the types don’t support EJkpebuLnklanpu?d]jcaòr EJkpebuLnklanpu?khha_pekj?d]jcà. These interfaces are important in .NET because they are used to notify clients, typically binding clients that a property value has changed. The reason why these interfaces were left out of the autogeneration is because the ADO.NET Data Services team wanted these classes to be as clean as possible. If you have clients that require these binding interfaces, you can add these interfaces manually to the client types; an example of doing this for the ?qopkiano type is shown in Listing 3-8.

**86**

C H A P T E R 3 N A D O . N E T D A T A S E R V I C E S D E V E L O P M E N T

**Listing 3-8.** *Implementation of INotifyPropertyChanged Interface* lq^he_l]npe]h_h]oo?qopkiano6

Ouopai*?kilkjajpIkàh*EJkpebuLnklanpu?d]jcà

w

lq^he_arajpOuopai*?kilkjajpIkàh*Lnklanpu?d]jcaÀrajpD]j`han Lnklanpu?d]jcà7

lnkpa_pàrenpq]hrkèKjLnklanpu?d]jcà$opnejclnklanpuJ]ia%

w

eb$Lnklanpu?d]jcà9jqhh%

w

Lnklanpu?d]jcà$pdeo(jas

Ouopai*?kilkjajpIkàh*Lnklanpu?d]jcaÀrajp

=nco$lnklanpuJ]ia%%7

y

y

***

lq^he_opnejc=``naoo

w

cap

w

napqnjpdeo*[=``naoo7

y

oap

w

eb$r]hqa9pdeo*[=``naoo%

w

pdeo*Kj=``naoo?d]jcejc$r]hqa%7

pdeo*[=``naoo9r]hqa7

pdeo*Kj=``naoo?d]jcà$%7

pdeo*KjLnklanpu?d]jcà$=``naoo%7

y

y

y

lner]paopnejc[=``naoo7

l]npe]hrkèKj=``naoo?d]jcejc$opnejcr]hqa%7

l]npe]hrkèKj=``naoo?d]jcà$%7

***

y

Now that we have examined some of the high- level features of the client assembly, let’s consume the Northwind data service using one of many .NET clients. To keep this exercise straightforward, you will consume the service using a Windows console application.

![Image 19](index-94_1.jpg)

C H A P T E R 3 N A D O . N E T D A T A S E R V I C E S D E V E L O P M E N T

**87**

**EXERCISE 3- 2: CONSUMING DATA SERVICES USING A .NET CLIENT**

The steps in this exercise outline how to consume data services using a simple .NET client console application.

**1.**

Create a new Console project in Visual Studio 2008 by selecting File ¢ New ¢ Project. Select the Console project type, enter **ClientConsoleApp** as the project name, and click OK.

**2.**

You must run the Northwind data service in order to add a service reference. Open the Northwind Data Service Visual Studio 2008 project and press Ctrl+F5 to run the service in debug mode. This should run the service in the browser as URL dppl6++hk_]hdkop6--,-+Jknpdsej`*or_+.

**3.**

Generate the .NET client proxy classes that will interact with the Northwind data service by right- clicking the ClientConsoleApp project and selecting Service Reference. In the dialog that appears, enter dppl6++hk_]hdkop6--,-+Jknpdsej`*or_+ in the Address text box and click Go. The Northwind data service should be shown in the left- hand pane of the dialog as you can see in Figure 3-6\. Enter **NorthwindDataService** in the Namespace text box and click OK.

**Figure 3-6.** *Adding the data service reference* **4.**

Add the code in Listing 3-9 to the existing Lnkcn]i*_o class in the console application to retrieve a complete list of customers from the data service. This is the same as entering dppl6++hk_]hdkop6--,-+

Jknpdsej`*or_+?qopkiano in a web browser.

**88**

C H A P T E R 3 N A D O . N E T D A T A S E R V I C E S D E V E L O P M E N T

**Listing 3-9.** *Retrieving a List of Customers*

qoejcOuopai7

qoejcOuopai*?khha_pekjo*Cajane_7

qoejcOuopai*Hejm7

qoejcOuopai*Patp7

qoejcOuopai*@]p]*Oanre_ao*?heajp7

qoejc?heajp?kjokha=ll*Jknpdsej`@]p]Oanre_a7

j]iaol]_a?heajp?kjokha=ll

w

_h]ooLnkcn]i

w

op]pe_rkeÌ]ej$opnejcWY]nco%

w

JknpdsejÀjpepeaojknpdsej`@]p]?pt9jas

JknpdsejÀjpepeao$jas

Qne$dppl6++hk_]hdkop6--,-+Jknpdsej`*or_+%%7

@]p]Oanre_aMqanu8?qopkiano:_qopkiano9

jknpdsej`@]p]?pt*?na]paMqanu8?qopkiano:$+?qopkiano%7

bkna]_d$?qopkiano_qopkianej_qopkiano%

w

?kjokha*SnepaHeja$Opnejc*Bkni]p$?qopkianE@6w,y(

?kil]ju

J]iaw-y(_qopkian*?qopkianE@(_qopkian*?kil]juJ]ia%%7

y

?kjokha*Na]`Heja$%7

y

y

y

**Language Integrated Query Support**

As outlined in Chapter 1, Language Integrated Query (LINQ) is a set of new features introduced in .NET Framework 3.0\. At the heart of LINQ is a set of collection extension methods called Standard Query Operators (SQOs). These methods represent a set of functions that can be performed on any data source and are similar to SQL statements such as OAHA?P, FKEJ, SDANA, CNKQL>U, and so forth. LINQ enables developers to perform a standard way of manipulating objects over multiple data sources such as LINQ to XML and LINQ to Dataset. Recently the library has been extended to support LINQ to Entities operations as part of the Entity Framework. This provides the same level of commonality while working with these disparate sources.

C H A P T E R 3 N A D O . N E T D A T A S E R V I C E S D E V E L O P M E N T

**89**

ADO.NET Data Services comes with its own LINQ provider for data services that allows you to write LINQ queries that are then transformed into URL- based query strings. This is because the data sources are exposed using EAjqian]^ha8P: and EMqanu]^ha8P: interfaces, which mean that these inherit the list of SQOs, which in turn allows LINQ statements to be written.

This is very helpful because it means that you don’t need to become a URL query linguist to use ADO.NET Data Services. It also reduces the amount of code required to write URL queries—you can just imagine all the string append functions you’d have to include otherwise!

LINQ to REST, as we will call this LINQ provider, supports most LINQ SQOs and translates LINQ query expressions or method call syntax into URL requests. The primary LINQ semantics that LINQ to REST doesn’t support are expanding, joining, and subquerying related data.

Grouping or aggregate operations such as =ju, and Cnkql>u, ?kqjp, I]t, Iej, and so forth are also disallowed. The issue with these expressions is that they cannot be mapped to the URL

in the target service, because the LINQ language is richer than the URL. If you try one of these operations, put a breakpoint after the query to the incorrect data services URL constructed from the LINQ expression.

Listing 3-10 shows an example of a supported LINQ query, which is equivalent to the URL-based @]p]Oanre_aoMqanu shown earlier in Listing 3-6\. Notice that the result of the query uses an anonymous type to cast the result of the query into a new type, @]p]Oanre_aMqanu8?qopkian:.

**Listing 3-10.** *LINQ Query Example*

@]p]Oanre_a?kjpatpoanre_a9jas@]p]Oanre_a?kjpatp$QNH%7

r]nmqanu9bnki_ejoanre_a*Oqllheano

knàn^u_*?kqjpnu

oaha_p_7

**WHAT ARE ANONYMOUS TYPES?**

Anonymous types provide a way of encapsulating a set of one or more public read- only properties. They are used by the compiler and avoid having to explicitly define the new type. They are typically used in LINQ

oaha_p expressions as they allow the creation of a new type from some of the properties from another type. For example, the following query will produce a new anonymous type that contains two read- only properties, ?khkn and Lne_a:

r]nlnk`q_pMqanu9bnkilnkèjlnk`q_po

oaha_pjaswlnk`*?khkn(lnk`*Lne_ay7

bkna]_d$r]nrejlnk`q_pMqanu%

w

?kjokha*SnepaHeja$?khkn9w,y(Lne_a9w-y(r*?khkn(r*Lne_a%7

y

**90**

C H A P T E R 3 N A D O . N E T D A T A S E R V I C E S D E V E L O P M E N T

**Creating, Updating, and Deleting Data (CUD Operations)** When performing Create, Read, Update, and Delete (CRUD) operations, three types of HTTP

success status codes are returned by the server. The main distinction between these status codes, which are listed in Table 3-3, is that the update and delete operations do not return a response body, whereas GET and POST do. All status codes are surfaced to the client except for HTTP GET, which is insulated from the client when querying the data service using

@]p]Oanre_aMqanu8P:. These status codes are useful to know when trying to debug issues with tools like Fiddler.

**Table 3-3.** *HTTP Operation Success Return Codes* **Operation**

**Success Code**

GET

200 OK

POST

201 Created

PUT

204 No- Content

DELETE

204 No- Content

MERGE

204 No- Content

The client assembly Ouopai*@]p]*Oanre_ao*?heajp*& contains base methods to handle CUD operations as listed in Table 3-4\. The basic flow to update changes from a client would be to use one or more of these methods to add, update, and delete entities in the

@]p]Oanre_a?kjpatp. Once the changes have been made to the local context, these are then persisted using the O]ra?d]jcao$% method on the @]p]Oanre_a?kjpatp. The client’s local

@]p]Oanre_a?kjpatp object contains all the entities that have been changed and sends these changes to the data service via the appropriate HTTP request (POST, PUT, DELETE, or UPDATE). The server will then attempt to update these changes to the data source using the EQl`]p]^ha interface and then return a @]p]Oanre_aNaolkjoa object back to the client. We will discuss the @]p]Oanre_aNaolkjoa object in the “Batching” section.

**Table 3-4.** *Client- Side CUD Methods*

**Method**

**Description**

=``Hejg

Marks a relationship link in the @]p]Oanre_a?kjpatp to be created (Note that this is a redundant method; we recommend you use OapHejg.)

=``K^fa_p

Marks the object in the @]p]Oanre_a?kjpatp to be added to the entity set

=pp]_dHejg

Attaches the link to an entity set

=pp]_dPk

Adds an entity to the @]p]Oanre_a?kjpatp

@ahapaHejg

Deletes the link from the @]p]Oanre_a?kjpatp

@ahapaK^fa_p

Marks the object in the @]p]Oanre_a?kjpatp to be deleted

@ap]_d

Removes entity from the @]p]Oanre_a?kjpatp

@ap]_dHejg

Removes the requested relationship from the @]p]Oanre_a?kjpatp OapHejg

Marks a relationship link in the @]p]Oanre_a?kjpatp to be created Ql`]paK^fa_p

Marks the object in the @]p]Oanre_a?kjpatp to be updated in the entity set

C H A P T E R 3 N A D O . N E T D A T A S E R V I C E S D E V E L O P M E N T

**91**

Each entity and link that is held within the context is tracked using an entity state that indicates whether the object has been added, updated, or deleted, or is unchanged. These states are then used by the K^fa_pOp]paI]j]can to determine which entities are sent for updating on the server. The entity states are listed in Table 3-5.

**Table 3-5.** *Entity State Enumerations*

**Enum Name**

**Description**

@ap]_dà

The entity was detached since the last O]ra?d]jcao$% call.

Qj_d]jcà

The entity is unchanged since the last O]ra?d]jcao$% call.

=`à`

The entity was added since the last O]ra?d]jcao$% call.

@ahapà

The entity was deleted since the last O]ra?d]jcao$% call.

Ikèbeà

The entity was deleted since the last O]ra?d]jcao$% call.

To demonstrate how to use CUD operations, we have provided examples that show inserting, updating, and deleting entities along with an example that shows how to perform an insert of an entity and its associations.

Creating Entities

If you want to insert a new record into the data source, you must first add the object into the local context before initiating O]ra?d]jcao$% to persist the change. There are two ways that this can be achieved: you can use either the overloaded method =``PkWAjpepuY or the =``K^fa_p method. When using the =``K^fa_p method, you avoid having to add the entity set string name to the method call. However you choose to do this, you must add the entity to the context before calling the O]ra?d]jcao$% method as shown in Listing 3-11.

**Listing 3-11.** *Inserting Data Example*

JknpdsejÀjpepeaoajpepeao9jasJknpdsejÀjpepeao$jasQne$dppl6++hk_]hdkop6--,-

+Jknpdsej`*or_+%%7

?qopkiano_qopkian9jas?qopkiano$%7

_qopkian*?qopkianE@9PAOP-7

_qopkian*?kil]juJ]ia9Paopejc?knlEj_7

_qopkian*?kjp]_pJ]ia9FkaOiepd7

_qopkian*?kjp]_pPepha9Lnaoeàjp7

_qopkian*=``naoo90,,,Pahacn]ld=rajqa(Oqepa2,,7

_qopkian*?epu9>angahau7

_qopkian*Nacekj9?=7

_qopkian*Lkop]h?kà9503,17

_qopkian*?kqjpnu9QO=7

ajpepeao*=``K^fa_p$?qopkiano(_qopkian%7

ajpepeao*O]ra?d]jcao$%7

**92**

C H A P T E R 3 N A D O . N E T D A T A S E R V I C E S D E V E L O P M E N T

Updating Entities

To successfully update an entity, you first need to load it into the @]p]Oanre_a?kjpatp by either querying the service or by attaching it to the context as shown in the last example. If you now change the new customer entity contact name field and call the Ql`]paK^fa_p$% method, this will mark the object to be updated before calling the O]ra?d]jcao$% method as shown in Listing 3-12.

**Listing 3-12.** *Updating Data Example*

_qopkian*?kjp]_pJ]ia9Fka>hkcco7

ajpepeao*Ql`]paK^fa_p$paop?qopkian%7

ajpepeao*O]ra?d]jcao$%7

Deleting Entities

If you want to delete an object from the server, use the @ahapaK^fa_p$% method to mark that the object is to be deleted; on the next persistence point the object will then be physically removed from the context. When deleting an object from the context, you need to load it into the context before calling the @ahapaK^fa_p$% method as shown in Listing 3-13\. This example shows the _qopkian object being materialized by LINQ and then returning the first object from the enumerable list via the BenopKn@ab]qhp$% method. This method uses generics to cast this object into the customer entity object.

**Listing 3-13.** *Deleting Data Example*

?qopkiano_qopkian9ajpepeao*Ata_qpa8?qopkiano:$jas

Qne$?qopkiano$#PAOP-#%(QneGej`*Nah]pera%%*BenopKn@ab]qhp$%7

ajpepeao*@ahapaK^fa_p$_qopkian%7

N**Tip** If you want to perform CUD operations against entities, they must be present in the context first. This can be achieved by loading the entity into the context. A round- trip to the server can be avoided if the object is created on the client, and then attached to the context via the =pp]_dPk method. This could be useful when you just want to delete an entity. In this case, all that is required is an instance of an object that has the appropriate entity key values set. You can achieve this by first creating an entity using the static construction method of the entity type. The entity should then be attached to the context before calling the @ahapaK^fa_p method and finally the O]ra?d]jcao$% method to remove it from the data service, which only requires a single trip to the server.

**Entity Associations**

Along with the ability of adding, deleting, and updating entities, it’s also possible to change the links of entities. The links essentially hold how the entities relate to one another; for example, a customer has one-to- many orders. Entity links have essentially three states, Added, Deleted, and Unchanged, as specified by the entity states enumeration.

C H A P T E R 3 N A D O . N E T D A T A S E R V I C E S D E V E L O P M E N T

**93**

To create links between entities, the OapHejg method on the @]p]Oanre_a?kjpatp is used.

This method has the following signature:

OapHejg$K^fa_pAjpepuOapOkqn_a(opnejcOkqn_aLnklanpu(K^fa_p AjpepuOapP]ncap%

When the method is used, it notifies the context that a link now exists between source and target entities that is represented by the Okqn_aLnklanpu parameter. If Okqn_aLnklanpu is not null, then the link is added in an Added state that is then sent by K^fa_pOp]paI]j]can on the next trip to the server. If Okqn_aLnklanpu is null, then the link is added in a Deleted state, which will then remove this link from the server; this works in a way similar to the @ahapaHejg method. Following is an example of using OapHejg:

ajpepeao*OapHejg$_qopkian(Knàno(knàn%7

To delete links, the method @ahapaHejg changes the state of the links that have been tracked to a Deleted state. It has a similar method signature to the OapHejg method, but the difference is that it will set the state of the link to Deleted instead of Added. Following is an example of using @ahapaHejg:

ajpepeao*@ahapaHejg$_qopkian(Knàno(knàn%7

It’s possible to detach a link that has been added incorrectly to the context using the

@ap]_dHejg method. This removes the link from the list of links that have currently been tracked by the context. This is useful when constructing and linking entities that will be updated on the server in a single round- trip operation.

**Merging Entities**

When modifying certain properties on an entity, you can merge these to the server by performing an HTTP MERGE operation. This operation ensures that only the properties that have changed will be updated, and all other properties will be preserved on the server. This is different from an HTTP PUT, which will overwrite the full entity. This feature also means that the payload is reduced because only the changed properties need to be sent in the request.

Currently there is no support in the Ouopai*@]p]*@]p]Oanre_ao*?heajp*& assembly for this type of operation. However, it is supported using calls from an HTTP library. A useful application of this feature is in an AJAX client where you only want to exchange a minimum amount of data with the server.

**Lazy Loading**

Lazy loading is a software design pattern that is used to defer the initialization of an object until it is needed. When data is requested from a data service, the entities- related data that is contained with its relationship links are not initially loaded, because loading this related data could involve a huge hit of potentially unneeded data. As explained in the last chapter, if related data is required in one hit, it can be loaded eagerly by using the atl]j` query string operator. There are two ways to handle the lazy loading of data: implicit and explicit. This distinction is very subtle but important. The implicit mode essentially means that the model handles the loading of related data and doesn’t require extra code to get this data. Basically, if you perform a query on the client side that requests related data, the client would go to the

**94**

C H A P T E R 3 N A D O . N E T D A T A S E R V I C E S D E V E L O P M E N T

server and get this data without any extra code to do so. The explicit method means that you need to explicitly load this related data by writing extra code.

ADO.NET Data Services reuses the Entity Framework V1 approach to loading data and by default employs the explicit model to load related data into the @]p]Oanre_a?kjpatp by using a Hk]`Lnklanpu$% method. This design decision was made by the ADO.NET Data Services development team because they wanted developers to be aware that every time they want related data they must explicitly use a method that would involve a round- trip to the data store. To implement the Hk]`Lnklanpu$% call, you just need to pass the entity object and the name of the relationship that you want to be loaded. An example of this code is shown in Listing 3-14.

**Listing 3-14.** *LoadProperty Method Example*

r]nmqanu9bnki_ejajpepeao*?qopkiano

sdana_*?qopkianE@99=HBGE

oaha_p_7

++Bkn_ai]pane]hev]pekjkb_qopkian]hbgeajpepu

?qopkiano]hbge9mqanu*=oAjqian]^ha8?qopkiano:$%*BenopKn@ab]qhp$%7

++Hk]`nah]pàknàno

ajpepeao*Hk]`Lnklanpu$]hbge(Knàno%7

++Bkna]_dknàn

bkna]_d$Knànokej]hbge*Knàno%

w

o^Naoqhp*=llaj`$Opnejc*Bkni]p$KnànE@9w,y(Knàn@]pa9w-yXnXj(

k*KnànE@(k*Knàn@]pa%%7

++Hk]`Knàn@ap]ehobkna]_dknàn

ajpepeao*Hk]`Lnklanpu$k(Knàn[@ap]eho%7

bkna]_d$Knàn[@ap]ehokèjk*Knàn[@ap]eho%

w

o^Naoqhp*=llaj`$Opnejc*Bkni]p$Lnk`q_pE@9w,y(Mq]jpepu9w-y(

QjepLne_a9w.yXnXj(k`*Lnk`q_pE@(k`*Mq]jpepu(k`*QjepLne_a%%7

y

y

Personally, we like the Hk]`Lnklanpu$% behavior because it makes programmers aware that the code will involve an extra round- trip. We can also see the point of view of the implicit lazy loading camp because of the extra code required to make these calls. Although the implicit method isn’t available by default, client- side code could be written to implement this feature.

**Asynchronous Actions**

If we need to perform multiple HTTP operations in a single persistence request or load large sets of data, we may need to perform these actions asynchronously to avoid blocking the current thread. The ADO.NET Data Services client .NET assembly supports these types of actions

C H A P T E R 3 N A D O . N E T D A T A S E R V I C E S D E V E L O P M E N T

**95**

by Begin/End method pairs (>acejAta_qpa$%/AjÀta_qpa$%, >acejAta_qpa>]p_d$%/

AjÀta_qpa>]p_d$%, >acejO]ra?d]jcao$%/AjÒ]ra?d]jcao$%, >acejHk]`Lnklanpu$%/

Aj`Hk]`Lnklanpu$%) that are implemented using the E=ouj_Naoqhp interface. An example of implementing the >acejAta_qpa$% method is shown in Listing 3-15\. In this example, notice the implicit cast of the LINQ anonymous type into a @]p]Oanre_aMqanu object. The reason for this is we must explicitly use the >acejAta_qpa method on the @]p]Oanre_aMqanu, which won’t be possible unless we do this casting.

**Listing 3-15.** *Begin/End Execute Async Method Example* lner]parkeÒkiaIapdk`$%

w

r]nmnu9bnki_ejajpepeao*?qopkiano

knàn^u_*?kil]juJ]ia

oaha_p_7

@]p]Oanre_aMqanu8?qopkiano:_qopkianMqanu9$

$@]p]Oanre_aMqanu8?qopkiano:%mnu7

++Op]nppdaata_qpekj

_qopkianMqanu*>acejAta_qpa$jas=ouj_?]hh^]_g$KjHk]`?kilhapa%(

_qopkianMqanu%7

y

lner]parkèKjHk]`?kilhapa$E=ouj_Naoqhpnaoqhp%

w

@]p]Oanre_aMqanu8?qopkiano:_qopkianMqanu9

$@]p]Oanre_aMqanu8?qopkiano:%naoqhp*=ouj_Op]pa7

Heop8?qopkiano:_qopkiano9_qopkianMqanu*AjÀta_qpa$naoqhp%*PkHeop$%7

++Ql`]paQEPdna]`

pdeo*Ejrkga

$$IapdkÈjrkgan%àhac]pa

w

***ql`]papda_kjpnkho

y%7

y

N**Note** In Silverlight and AJAX all interactions with the server by default are asynchronous, so the Asynchronous pattern must always be used in these clients. This is shown in Chapters 5 and 7 which discuss AJAX and Silverlight, respectively.

**96**

C H A P T E R 3 N A D O . N E T D A T A S E R V I C E S D E V E L O P M E N T

**Try Before You Buy**

To reduce round- trips to the server and to help with the writing of code to prevent errors, two useful methods are provided in the @]p]Oanre_a?kjpatp to check whether the entity already exists on the client:

s PnuCapAjpepu$Qneeàjpepukqp(kqpAjpepuOap%

s PnuCapQne$k^fa_pAjpepuOap(Qneeàjpepukqp%

The PnuCapAjpepu and PnuCapQne methods are similar in that they will return either a reference to an entity set object or a URL that points to the entity set object. Listing 3-16 shows an example of the PnuCapAjpepu method that checks whether the =HBGE customer is already loaded in the client’s context. The reason why these methods are helpful for writing of preven-tative code is because if you try to add a link to an entity that doesn’t exist in the context, an exception is thrown in the client, so it’s helpful to check first.

**Listing 3-16.** *TryGetEntity Example*

++PnuCapQnep]gaopda]^okhqpaQNEbkn]naokqn_a

Qne_qopQne9jasQne$+?qopkiano$#=HBGE#%(QneGej`*Nah]peraKn=^okhqpa%7

eb$ajpepeao*PnuCapAjpepu8?qopkiano:$_qopQne(kqp_qopkian%%

w

?kjokha*SnepaHeja$?qopkianateopo%7

y

ahoa

w

?kjokha*SnepaHeja$?qopkian`kaoj#pateopo%7

y

**More Data Services Features**

The features listed in Table 3-6 demonstrate that ADO.NET Data Services isn’t just another data access layer. It has built- in features that support some of the most common issues faced in software development, such as batching and concurrency. It also has features that can simplify how to handle media data. The table shows the feature and the query string operation that the feature applies to. These query string operators work in a way similar to the standard query string operators knàn^u, atl]j`, and so forth shown in Chapter 2.

**Table 3-6.** *More Data Services Features*

**Feature**

**Operation**

**Description**

Scalar values

r]hqa

Return the scalar value from an entity column.

Data interceptors

N/A

Capture queries and change data requests before being executed.

Service operations

N/A

Provide additional RESTful methods on the interface.

Batching

^]p_d

Performs batch processing. Batch responses are always of type multipart/mixed that can contain a mixture of HTTP success and failures.

Concurrency

N/A

Implemented in data services using HTTP ETags.

C H A P T E R 3 N A D O . N E T D A T A S E R V I C E S D E V E L O P M E N T

**97**

**Scalar Values**

ADO.NET Data Services supports the notation of a scalar value that can be returned from a member property on an entity. This is achieved by appending a r]hqa query string operator to the end of the query; for example, +Jknpdsej`*or_+Lnk`q_po$-%+Lnk`q_pJ]ia+ r]hqa will return the raw product name. This is useful when you want to just show a raw value without the XML goo around it. The r]hqa modifier is referred to as a **dereference operator** because you’re asking for just the raw data of the requested property. This operator works solely on scalar properties and cannot be applied to a collection of entities or to an individual entity because there is no concept of a default value for these types. If you try to use +Jknpdsej`*or_+

Lnk`q_po+ r]hqa, for example, you will receive an HTTP 400 “Bad Request” exception.

You’re probably thinking, “Big deal. Why bother when I can just serialize the data service feed into a client- side object and then just reference one of the properties?” However, there is more to this than meets the eye, because the r]hqa operator supports MIME types that can be returned from URL queries. In the previous example, by default the Lnk`q_pJ]ia that is returned uses the text MIME type to output a string. If this value holds binary data for an image, using the r]hqa operator will automatically convert the binary data to an image. This saves having to write code to handle image data. The r]hqa operator supports MIME types by decorating the data service class with the WOuopai*@]p]*Oanre_ao*IeiaPulaY attribute. This attribute enables developers to specify that when properties are accessed using the r]hqa operator, they will be returned as the IeiaPula given in this attribute. Another feature of the r]hqa operator is that it’s possible to update individual properties of an entity directly without sending the full object to the server.

The following exercise gives an example of how the r]hqa operator could be used to return a simple HTML page that displays a list of customer rankings. This example adds a service operation to your Northwind data service that returns a HTML page.

**EXERCISE 3- 3: EXPOSING HTML PAGES WITHIN A DATA SERVICE**

In this exercise you will add a new service operation to the Northwind data service that you created in the last chapter. This operation will show how you can serve a raw HTML page via the r]hqa operator.

**1.**

Open up the &*_o code file for the Northwind data service.

**2.**

Add the following IeiaPula attribute to the data service class definition: WOuopai*@]p]*Oanre_ao*IeiaPula$?qopkianKnàno(patp+dpih%Y

**3.**

Copy the code in Listing 3-17 into the data service class. This method performs LINQ query “projection”

that will create a sorted list of anonymous objects that contains basic customer details and a count of their orders.

**Listing 3-17.** *Serving the HTML Web Page*

WOejchaNaoqhpY

WSa^CapY

lq^he_EMqanu]^ha8opnejc:?qopkianKnàno$%

w

r]nknàn?kqjpo9

$bnki_ejpdeo*?qnnajp@]p]Okqn_a*?qopkiano

![Image 20](index-105_1.jpg)

**98**

C H A P T E R 3 N A D O . N E T D A T A S E R V I C E S D E V E L O P M E N T

oaha_pjasw_*?qopkianE@(_*?kil]juJ]ia(

_*?kjp]_pJ]ia(Knàn?kqjp9_*Knàno*?kqjp$%y%

*Knàn>u@ao_ajèjc$k9:k*Knàn?kqjp%7

opnejc_qopkianKnànN]jgejc97

bkna]_d$r]nknàn?kqjpejknàn?kqjpo%

w

_qopkianKnànN]jgejc'9Opnejc*Bkni]p$?qopkianE@6w,y(

?qopkianJ]ia6w-y(?kjp]_pJ]ia6w.y(Knàno6w/y8^n:(

knàn?kqjp*?qopkianE@(knàn?kqjp*?kil]juJ]ia(

knàn?kqjp*?kjp]_pJ]ia(knàn?kqjp*Knàn?kqjp%7

y

napqnjjasopnejcWY

w

8dpih:'

8da]`:8pepha:?qopkianN]jgejc8+pepha:8+da]`:'

8^kù:8d-:?qopkianN]jgejc8+d-:'

_qopkianKnànN]jgejc'

8+^kù:8+dpih:

y*=oMqanu]^ha$%7

y

**4.**

Rebuild the service, press F5, and navigate to dppl6++hk_]hdkop6--,-+Jknpdsej`*or_+

?qopkianKnàno+ r]hqa to view the HTML output in a browser as shown in Figure 3-7.

**Figure 3-7.** *Customer Ranking page*

C H A P T E R 3 N A D O . N E T D A T A S E R V I C E S D E V E L O P M E N T

**99**

Another useful application that springs to mind is the manipulation of images. In the past it has been generally difficult to write code to access, insert, and update images to a database.

Often you would need to chunk the data, handle binary streams, and so forth. Now in ADO.NET

Data Services the client just needs to perform a simple HTTP PUT operation and the image is uploaded directly into the database. In addition we can use a simple data repeater control that points to our image data that will then render a collection of these images’ r]hqao directly in the browser in a single hit. This will be possible once the ADO.NET Data Services team has shipped an ASP.NET data source control called @]p]Oanre_a@]p]Okqn_a. The capability to handle images has already been acted upon in the Windows Live Photo Atom API, which enables web sites to view and update Windows Live photo albums using the Atom Publishing Protocol (AtomPub). This API uses similar semantics to those of ADO.NET Data Services.

**Data Interceptors**

Data interceptors allow developers to add custom business logic on the server before queries or changes are executed. This logic runs within the processing request/response pipeline on the server, which is why the name “interceptor” is used. Data interceptors are typically used for custom validation and security logic to be executed on a per- request basis. There are two types of interceptors that can be created: query and change. Interceptors only work on the entity sets that are exposed by the data service. To create an interceptor, you need to create a custom method on the data service that is decorated with either the WMqanuEjpan_alpknY or the W?d]jcaEjpan_alpknY attribute.

**Query Interceptors**

A **query interceptor** is essentially a lambda expression that is returned and added to a query provider before it is run. An example of an implementation of the query interceptor is shown in Listing 3-18\. If we break down this query interceptor in parts, the expression we have, 8Bqj_:, takes an input value, the ?qopkiano entity set, and returns a Boolean value based on whether the ?qopkiano entity set passes the filter or not. The actual filter expression (true/false) is held in the lambda expression that is created: _9:_*?kqjpnu99QO=. This filter expression is actually passed on to the query provider (EMqanu]^ha8P:) which will execute this expression along with the URL query that has been specified; that is, +?qopkiano;behpan9?epuam#Jas Ukng# will still be executed along with the extra filter on the ?kqjpnu. As you can see from the query interceptor in our example, this restricts users from querying anything other than customers in the USA, which is a simple security feature.

**Listing 3-18.** *Query Interceptors Example*

WMqanuEjpan_alpkn$?qopkiano%Y

lq^he_Atlnaooekj8Bqj_8?qopkiano(^kkh::KjMqanuejc?qopkiano$%

w

++Kjhunapqnj_qopkianobnkiQO=

napqnj_9:_*?kqjpnu99QO=7

y

**100**

C H A P T E R 3 N A D O . N E T D A T A S E R V I C E S D E V E L O P M E N T

The following points summarize the creation of a query interceptor and error handling: s !PUBLICMETHODISCREATEDINYOURDATASERVICETHATISDECORATEDWITH

WMqanuEjpan_alpkn$8AjpepuOap:Y. The entity set literal given is the interceptor that is applied to that entity set.

s 4HEMETHODMUSTRETURNALAMBDAEXPRESSION8Bqj_8P(^kkh::) and cannot accept any parameters. The generic type 8P: needs to be the base entity set that the interceptor applies.

s )FANERRORISTHROWNPROCESSINGISCOMPLETE and the error is returned in an HTTP

response.

**WHAT ARE LAMBDA EXPRESSIONS?**

A **lambda expression** is an anonymous function that can contain both expressions and statements and can be used to create delegates or expression tree types. All lambda expressions use the 9: operator, which indicates that the left- hand side “goes to” the right- hand side. The left- hand side of the operator specifies the input parameters, and the right- hand side has the expression or statement block. There are two types of lambda functions: a lambda expression and a lambda statement. The main difference is that a lambda expression is used to create expression trees whereas lambda statements are used to construct string output and cannot be used in expression trees.

$Ejlqpl]n]iapano%9:$AtlnaooekjPnaaknOp]paiajp%

An **expression tree** is a tree- shaped structure with each node representing a different part of the expression that is being used.

Lambda expressions and expression trees are extensive topics that are outside the scope of this book. For more information, the following *MSDN Magazine* article gives a good overview: dppl6++iòj*ie_nkokbp*

_ki+iòji]c+eooqao+,3+,5+>]oe_Ejopej_po. Additionally, there are many books on the topic such as *Pro LINQ: Language Integrated Query in C# 2008* by Joseph C. Rattz, Jr. (Apress, 2007).

**Change Interceptors**

A **change interceptor** is used to intercept changes to an underlying data source. This is useful when validation or security measures need to be applied before updates are allowed. The change interceptor is a method that has a void result and accepts only two parameters: an entity set and an Ql`]paKlan]pekjo enumeration. The Ql`]paKlan]pekjo of the enumeration is automatically set by data services to the HTTP operation that is currently being executed; for example, ?d]jca equals PUT, Ejoanp equals POST, @ahapa equals DELETE, and Jkja means no operations are performed on resource. The change interceptor shown in Listing 3-19 performs a validation check on an insert or update action.

C H A P T E R 3 N A D O . N E T D A T A S E R V I C E S D E V E L O P M E N T

**101**

**Listing 3-19.** *Change Interceptor Example*

W?d]jcaEjpan_alpkn$Oqllheano%Y

lq^he_rkèKjOqllheano?d]jca$Oqllheanooqllhean(Ql`]paKlan]pekjo

]_pekj%

w

eb$]_pekj99Ql`]paKlan]pekjo*?d]jcaxx]_pekj

99Ql`]paKlan]pekjo*Ejoanp%

w

++?kjp]_pj]iaiqop^a]hld]_d]nokjhu

eb$jasNacat$ÎWZ])v=)VYÏ%*EoI]p_d$oqllhean*?kjp]_pJ]ia%%

w

pdnksjas@]p]Oanre_aAt_alpekj$0,,(Oqllheano?kjp]_pj]iaiqop _kjp]ej]hld]_d]n]_panokjhu%7

y

y

y

The following points summarize the creation of a change interceptor and error handling: s !PUBLICMETHOD is created in your data service that is decorated with W?d]jcaEjpan_alpkn$8AjpepuOap:Y. The entity set literal given is the interceptor that is applied to that entity set.

s 4HEMETHODSHOULDRETURNAVOIDANDONLYHAVETWOARGUMENTSTHEENTITYSETANDAN

enumeration that defines the action—update, delete, insert—that is being requested.

s 4HEENTITYSETISANOBJECTREFERENCESO it can be changed or set to a completely different object.

s )FANERROR is thrown, processing is complete and the error is returned in an HTTP

response. Any changes to the underlying data source are rolled back.

**Service Operations**

Service operations provide another way of exposing additional resources from the URL and can be used to add additional business logic, validation, and security rules that might be required. This is useful when a situation arises to add something that doesn’t quite fit the standard ADO.NET Data Services interface. Service operations are implemented by using either the WSa^CapY attribute for addressable querying or the WSa^EjrkgaY attribute for insert, update, and delete operations. To implement a service operation, a public instance method needs to be defined on the data service, which has to be decorated by one of these two attributes. Let’s implement two service operations on the Northwind data service as shown in Listing 3-20.

**102**

C H A P T E R 3 N A D O . N E T D A T A S E R V I C E S D E V E L O P M E N T

**Listing 3-20.** *Service Operations Examples*

WSa^CapY

lq^he_EMqanu]^ha8Oqllheano:Oqllheano>u?kqjpnu$opnejc_kqjpnu%

w

napqnjpdeo*?qnnajp@]p]Okqn_a*Oqllheano*Sdana$o9:o*?kqjpnu99

_kqjpnu%7

y

WSa^EjrkgaY

lq^he_rkèQl`]paOqllhean?kqjpnu$opnejcoqllheanE@(opnejc_kqjpnu%

w

Oqllheanooqllhean9pdeo*?qnnajp@]p]Okqn_a*Oqllheano*Sdana$OqllheanE@(

jasK^fa_pL]n]iapan$<OqllheanE@(oqllheanE@%%*Benop$%7

eb$oqllhean9jqhh%

w

oqllhean*?kqjpnu9_kqjpnu7

pdeo*?qnnajp@]p]Okqn_a*O]ra?d]jcao$%7

y

y

To access the WSa^CapY service operation from the browser, you just need to enter

+Jknpdsej`*or_+Oqllheano>u?kqjpnu;_kqjpnu9#QO=#. This will return all suppliers that reside in the USA. A nice feature of this service operation is that the return type is EMqanu]^ha8P: for GET requests. The EMqanu]^ha8P: interface allows further decomposition of the results, which basically allows further query operators to be appended to the URL. This means that the service operation can act in a RESTful way like any other resource and has access to the full range of ADO.NET Data Services features; for example, the following URL allows the results that are returned to be ordered: +Jknpdsej`*or_+Oqllheano>u?kqjpnu;_kqjpnu9#QO=#" knàn^u9?epu.

To ensure that data services conform to a RESTful model, there are certain restrictions on how service operations can be represented:

s /NLYMETHODSTHATAREDECORATEDWITHWSa^CapY and WSa^EjrkgaY attributes are classed as service operations.

s 3ERVICEOPERATIONSCANONLYACCEPTWejY parameters.

s )FPARAMETERSAREDEFINEDTHETYPEOFPARAMETERMUSTBEPRIMITIVESTRINGSINTEGERS

Boolean, etc.).

s -ETHODSCANRETURNONLYVOIDEAjqian]^ha8P:, or EMqanu]^ha8P:. The generic type 8P: must represent a resource type that is present in the data model. If EAjqian]^ha8P: is used, no further decomposition is allowed (e.g., you cannot add more query strings onto the URL).

C H A P T E R 3 N A D O . N E T D A T A S E R V I C E S D E V E L O P M E N T

**103**

**Batching**

Two forms of batching are supported by ADO.NET Data Services: simple and advanced. The simple batching option isn’t really an option because it is provided by default on the querying and update semantics on normal data services usage. Nevertheless, this is still batching because multiple results can be acted upon in one hit. For example, when querying entities you can perform a batch- like option when you use the atl]j` query string operator to retrieve multiple related entities. Similarly, you are doing a form of batching when you insert a resource (e.g., ?qopkian) and attach related resources inline (e.g., Knàno).

In most cases simple batching can be used to solve business requirements. However, in certain circumstances there could be a requirement to batch multiple HTTP requests on the client before submitting these in a single atomic HTTP POST to the server. This could occur when an application has a data source of related and unrelated entities. To query the unrelated entities would not be possible using the atl]jòption because there are no navigation links; also, to save these entities would involve multiple round- trips, which cannot guarantee the atomicity requirement.

The batching semantics that are implemented in ADO.NET Data Services use the

^]p_d query operation that is appended to the URL. This is appended to the URL either when the O]ra?d]jcaoKlpekjo*>]p_d is used on the O]ra?d]jcao$% method or when using the Ata_qpa>]p_d method.

We can demonstrate how advanced batching works by capturing HTTP requests in Fiddler. To enable us to do this, we must first swap from Visual Studio Web Development Server to IIS as outlined in the “Hosting Data Services” section in Chapter 2\. Now we’ll demonstrate what happens when batching isn’t switched on. To do this, we’ll make multiple changes to the context without using batching. In this example we will update the properties on two products before persisting these to the server, as shown in Listing 3-21.

**Listing 3-21.** *Saving Changes Without Batching* JknpdsejÀjpepeaoajpepeao9jas

JknpdsejÀjpepeao$dppl6++dkop+Jknpdsej`@]p]Oanre_a+Jknpdsej`*or_%7

ajpepeao*IancaKlpekj9IancaKlpekj*Kransnepa?d]jcao7

Heop8Lnk`q_po:lnk`q_po9$bnkilejajpepeao*Lnk`q_po

sdanal*Lnk`q_pE@99-xxl*Lnk`q_pE@99.

oaha_pl%*PkHeop$%7

lnk`q_poW,Y*QjepLne_a91,7

lnk`q_poW-Y*QjepLne_a9-,7

++I]ng]oQl`]paèjajpepeao

ajpepeao*Ql`]paK^fa_p$lnk`q_poW,Y%7

ajpepeao*Ql`]paK^fa_p$lnk`q_poW-Y%7

++O]ra_d]jcaosepdkqp^]p_dejc

ajpepeao*O]ra?d]jcao$O]ra?d]jcaoKlpekjo*Jkja%7

**104**

C H A P T E R 3 N A D O . N E T D A T A S E R V I C E S D E V E L O P M E N T

When the code is executed, two separate HTTP 204 responses are received for the two separate updates from the request. This is normal operation for the exchange of HTTP traffic for data services because the client communicates with the server by sending a single HTTP

verb, header, and body request for each part of the request separately. The response returned from the server, which has a one-to- one relationship with the request, is shown in Listing 3-22.

**Listing 3-22.** *Normal HTTP Request and Response* Namqaop

CAP+Jknpdsej`@]p]Oanre_a+Jknpdsej`*or_+Lnk`q_poDPPL+-*-

Qoan)=cajp6Ie_nkokbp=@K*JAP@]p]Oanre_ao

=__alp6]llhe_]pekj+]pki'tih(]llhe_]pekj+tih

Dkop6]`kjap)`]p])lk_

Lnktu)?kjja_pekj6Gaal)=hera

***

Naolkjoa

DPPL+-*-.,,KG

@]pa6Oqj(-1Fqj.,,4..6/16/-CIP

Oanran6Ie_nkokbp)EEO+2*,

T)Lksanà)>u6=OL*JAP

T)=olJap)Ranoekj6.*,*1,3.3

?]_da)?kjpnkh6jk)_]_da

?kjpajp)Pula6]llhe_]pekj+]pki'tih7_d]noap9qpb)4

?kjpajp)Hajcpd6-.-5.1

8;tihranoekj9-*,aj_kèjc9Ïqpb)4Ïop]j`]hkja9uao;:

8baà:

8ajpnu:

8))Ajpepu?kjpajp)):

8+ajpnu:

8+baà:

To demonstrate a batching request, we change the last line of our code to the following:

@]p]Oanre_aNaolkjoanaolkjoa9

ajpepeao*O]ra?d]jcao$O]ra?d]jcaoKlpekjo*>]p_d%7

Executing the query again will return a single HTTP 202 response as shown in Listing 3-23.

**Listing 3-23.** *Batching HTTP Request and Response* Namqaop

LKOP+`]p]oanre_a*or_+ ^]p_dDPPL+-*-

Dkop6hk_]hdkop

?kjpajp)Pula6iqhpel]np+ietà7^kqj`]nu9^]p_d$/21..]`3)b_31)0^12)4_3-)12,3-/4/a33^%

C H A P T E R 3 N A D O . N E T D A T A S E R V I C E S D E V E L O P M E N T

**105**

))^]p_d$/21..]`3)b_31)0^12)4_3-)12,3-/4/a33^%

?kjpajp)Pula6iqhpel]np+ietà7^kqj`]nu9

_d]jcaoap[4]2-.5-,)234_)0/42)]].,)5aaaà_`53,3

?]_da)?kjpnkh6jk)_]_da

**Naolkjoa**

))^]p_dnaolkjoa[,/`501-/)4041)0`25)4__3)b2/a]1^30,b,

?kjpajp)Pula6iqhpel]np+ietà7^kqj`]nu9

_d]jcaoapnaolkjoa[.3/,-a^.)bà^)0ab_)^5_,)1/0ab,ba,1ba

***W>]p_dànaolkjoa-Y***

))_d]jcaoapnaolkjoa[.3/,-a^.)bà^)0ab_)^5_,)1/0ab,ba,1ba

?kjpajp)Pula6]llhe_]pekj+dppl

?kjpajp)Pn]joban)Aj_kèjc6^ej]nu

DPPL+-*-.,0Jk?kjpajp

?kjpajp)E@6/

?]_da)?kjpnkh6jk)_]_da

?kjpajp)Pula6iqhpel]np+ietà7^kqj`]nu9

^]p_dnaolkjoa[,/`501-/)4041)0`25)4__3)b2/a]1^30,b,

@]p]Oanre_aRanoekj6-*,7

***W>]p_dànaolkjoa.Y***

))_d]jcaoapnaolkjoa[.3/,-a^.)bà^)0ab_)^5_,)1/0ab,ba,1ba

?kjpajp)Pula6]llhe_]pekj+dppl

?kjpajp)Pn]joban)Aj_kèjc6^ej]nu

DPPL+-*-.,0Jk?kjpajp

?kjpajp)E@60

?]_da)?kjpnkh6jk)_]_da

@]p]Oanre_aRanoekj6-*,7

))_d]jcaoapnaolkjoa[.3/,-a^.)bà^)0ab_)^5_,)1/0ab,ba,1baÍ

))^]p_dnaolkjoa[,/`501-/)4041)0`25)4__3)b2/a]1^30,b,))

Batches consist of one or more MqanuKlan]pekjo and one or more ?d]jcaOapKlan]pekjo.

The MqanuKlan]pekj typically contains HTTP GET requests, whereas the ?d]jcaOapKlan]pekj contains HTTP POST, PUT, and DELETE operations. Batch operations are sent over HTTP

using multipart/mixed MIME messages. This approach enables physical separation between binary and text- based content both in the request and the response. The batch response contains one or more MqanuNaolkjoas and ?d]jcaOapNaolkjoas for each request received. This rule is broken if there is an exception with any of the ?d]jcaOap operations in the batch. This is because ?d]jcaOaps are atomic, so if any fail, instead of having a separate failure for each

**106**

C H A P T E R 3 N A D O . N E T D A T A S E R V I C E S D E V E L O P M E N T

request, a single HTTP response is returned. This will result in the complete batch transaction rolling back.

**Implementing Concurrency**

If you ever have taken a serious course on computer science, you know the concurrency topic always comes up. The lecturer would cover hours of theory about distributed computing, semaphore timeouts, mutual exclusion, race conditions, deadlocks, and starvation. This topic left me (John) uninspired as I personally couldn’t find anything about it that really excited me—that was until I got into the working world and realized that it’s actually quite important!

Concurrency is a property of several computational processes executed at the same time: it is essential for scaling large distributed systems because you want multiple servers to be able to interact with multiple resources at the same time. The problem occurs when data needs to be changed simultaneously. Suddenly, you must understand the state of the original request and compare it against the new request. Also, you need to make sure if you’re going to change some data that you lock other users before your change has been executed. This is where the lecturer’s words of semaphore timeouts, mutual exclusion, and other concepts start ringing in your ears.

To achieve atomic concurrency on resources, generally you need something to compare against to recognize whether the resource has changed. In legacy applications a version number would be used to increment every time you did a change. If your version number didn’t match, a concurrency exception would occur. In modern applications, well- architected database structures contain timestamps that can be used to determine whether an individual row has changed from the last request. This mechanism is also used in replication when you want to sync multiple offline databases.

In practice, different types of applications have different requirements for concurrency, and essentially you either care about concurrency or you don’t! If you don’t care about concurrency, by default ADO.NET Data Services uses a “last change wins” model, which means that every change will be overwritten with the last without any checks. If concurrency is something that concerns you, you’ll be glad to know ADO.NET Data Services implements a concise way of handling the situation and stays within HTTP standards.

This concept is called the Entity Tag (ETag), which is described in the HTTP 1.1 Specification. The ETag is essentially an HTTP response header that is placed in responses from the web server. The ETag can be any field that is suitable for concurrency checking, such as a timestamp or a version number. When you modify any entities, the ETag value is sent in an HTTP If- Match request header, which is then checked against the value stored on the server.

If the ETag doesn’t match, an HTTP 412 “Precondition Failed” status response is returned from the server. This status response indicates that the request was unsuccessful because one of the client’s conditions has not been met, which in our case occurred because the value in the If- Match header didn’t match the server. The flow of a concurrency request is illustrated in Figure 3-8.

C H A P T E R 3 N A D O . N E T D A T A S E R V I C E S D E V E L O P M E N T

**107**

HTTP GET

Http Header : ETAG “xxxeert”

Resource

HTTP PUT,

DELETE,

UPDATE

Http Header : If-Match :“xxxeert”

Client

Updated Resource

Server

Success : HTTP 2*

Concurrency Failure: HTTP Exception 412

**Figure 3-8.** *Concurrency request/response*

To implement concurrency tokens using ETags, the framework has to have a consistent view of a resource at a given point in time. The ADO.NET Data Services framework only performs concurrency checking on resources that have been explicitly marked by the developer.

This is achieved by the development team first identifying a set of properties that will always change on each update to the resource. A timestamp property is the perfect candidate for an ETag because it has the consistency that is required for ETag semantics. Therefore, the first step to achieve concurrency checking is to add the timestamp property to each entity in the underlying physical data structure. If the data source is served by another application or is owned by a third party, these changes are not possible, so other concurrency properties must be found. The ADO.NET Data Services framework accommodates this problem and provides the ability to mark one or more properties on the data model that will make up the ETag “concurrency token.” The ETag is implemented by using a WAP]cY attribute on classes as shown in Listing 3-24 or as an annotation in the EDM.

**Listing 3-24.** *ETag Attribute on CLR Class*

W@]p]Oanre_aGau$Nk_gOp]nEj`q_paaE@%Y

WAP]c$@]paIkèbeà%Y

lq^he__h]ooEj`q_paa

w

lq^he_ejpNk_gOp]nEj`q_paaE@wcap7oap7y

lq^he_opnejcBenopJ]iawcap7oap7y

lq^he_opnejcH]opJ]iawcap7oap7y

lq^he_^kkhCnkqlwcap7oap7y

**108**

C H A P T E R 3 N A D O . N E T D A T A S E R V I C E S D E V E L O P M E N T

lq^he_opnejcLanbknian?]packnuwcap7oap7y

lq^he_ejpUa]nEj`q_pàwcap7oap7y

lq^he_@]paPeia@]paIkèbeàwcap7oap7y

y

To set concurrency checking for entities in the Entity Framework Model, the concurrency mode for each property needs to be set to Betà, which will assign the WAP]cY attribute to these properties. If the ADO.NET Data Services framework encounters a class that has properties that have been tagged with the WAP]cY attribute, it will use the ETag rules; otherwise, it will refer back to the default persistence of “last change wins.”

According to the HTTP specification, the ETag property should be applied to the HTTP

header when resources are returned from the server. This perfectly fits into the Atom Publishing Protocol rules when working with individual resources, but when there is a collection of resources, this doesn’t work at all. This is because now we have a single ETag in the HTTP

header for multiple resources. The ADO.NET Data Services framework solves this issue by applying the ETag to individual resources as part of the collection that is returned. In JSON

the ETag is applied to the [[iap]`]p] property for JSON. Essentially, this means that the ETag header that is returned in the header for collections is ignored. Listing 3-25 gives an example of a returned collection showing these ETag values.

**Listing 3-25.** *ETag in Data Feeds*

=pkiBkni]psepdAP]c

8baà:

8ajpnui6pula9JknpdsejÌkàh*?qopkiano

i6ap]c9#=hbnaò!.,Bqppangeopa#(#I]ne]!.,=jàno#:

8))Ajpepu?kjpajpo)):

***

8+ajpnu:

8ajpnui6pula9JknpdsejÌkàh*?qopkiano

i6ap]c9#=j]!.,Pnqfehhk!.,Ail]nà]`ko

!.,u!.,dah]`ko#(#=j]!.,Pnqfehhk#:

8))Ajpepu?kjpajpo)):

***

8+ajpnu:

8+baà:

FOKJBkni]psepdAP]c

C H A P T E R 3 N A D O . N E T D A T A S E R V I C E S D E V E L O P M E N T

**109**

w`6

W

w

[[iap]`]p]6

w

QNH6dppl6++hk_]hdkop6--,-+Jknpdsej`*or_+?qopkiano$X#=HBGEX#%(

ap]c6XX#=hbnaò!.,BqppangeopaX#(X#I]ne]!.,=jànoX#X(

pula6JknpdsejÌkàh*?qopkiano

y(

8))Ajpepu?kjpajpo)):

***

y(

w

[[iap]`]p]6

w

QNH6dppl6++hk_]hdkop6--,-+Jknpdsej`*or_+?qopkiano$X#=J=PNX#%(

ap]c6XX#=j]!.,Pnqfehhk!.,Ail]nà]`ko!.,u!.,dah]`koX#(

X#=j]!.,PnqfehhkX#X(pula6JknpdsejÌkàh*?qopkiano

y

8))Ajpepu?kjpajpo)):

***

y

y

The concurrency tokens are validated against the server every time an HTTP PUT, DELETE, or POST request is sent. Data services by default will do a concurrency comparison on the server whenever a concurrency attribute is defined on an entity. This puts an emphasis on the client to include the If- Match header with the correct values; and by default this must be included on concurrency resources. There are occasions when the client doesn’t know this concurrency token, or when you might want to overwrite the resource even though there is a potential concurrency problem. ADO.NET Data Services uses the If- Match=“*” header, which means “any value will match,” to force the overwriting of resources. Following is an exercise that shows how to implement concurrency on the Northwind Entity Data Model that you created in the last chapter.

**EXERCISE 3- 4: IMPLEMENTING CONCURRENCY**

This exercise uses the Northwind database to demonstrate how to add concurrency tokens to an Entity Data Model. It then demonstrates a concurrency violation by using Fiddler. You will include concurrency checking for the =``naoo, ?epu, and Lkop]h?kà properties of the Oqllheano entity.

**1.**

In the Northwind Entity Data Model, highlight the =``naoo field property of the Oqllheano entity. In the Properties area modify the Concurrency Mode setting to Fixed as shown in Figure 3-9\. Repeat this process for the ?epu and Lkop]h?kà fields. Once this has been done, close down the model and rebuild the Northwind project.

![Image 21](index-117_1.jpg)

**110**

C H A P T E R 3 N A D O . N E T D A T A S E R V I C E S D E V E L O P M E N T

**Figure 3-9.** *Changing the concurrency option in the Entity Framework* **2.**

Run the Northwind Visual Studio project by pressing Ctrl +F5\. Open up Fiddler, enter dppl6++hk_]hdkop6--,-+Jknpdsej`*or_+Oqllheano$-% into the Request Builder, and perform an HTTP GET of this data. If you review the response in the Session Inspector in Fiddler, you should see that the ETag HTTP header contains AP]c6S+#05!.,Ceh^anp!.,Op*-#(#H=#(#A?-!.,0O@#.

**3.**

In Fiddler enter the header and request body shown in Listing 3-26, change the HTTP verb to PUT, and then click Execute. This will attempt to modify the ?epu value to Hkj`kj, which will fail with an HTTP 412 status code with the error description “The etag value in the request header does not match with the current etag value of the object.”

**Listing 3-26.** *Concurrency Request*

NamqaopDa]àn

Qoan)=cajp6Bè`han

Dkop6]`kjap)`]p])lk_

?kjpajp)Pula6]llhe_]pekj+fokj

=__alp6]llhe_]pekj+fokj

?kjpajp)Hajcpd6/-/

Eb)I]p_d6S+#05!.,Ceh^anp!.,Op*-#(#H=#(#A?-!.,0O@#

**Namqaop>kù**

w

OqllheanE@6-(

?kil]juJ]ia6Atkpe_Hemqeò(

?kjp]_pJ]ia6?d]nhkppa?kklan(

?kjp]_pPepha6Lqn_d]oejcI]j]can(

=``naoo605Ceh^anpOp*(

?epu6Hkj`kj(

C H A P T E R 3 N A D O . N E T D A T A S E R V I C E S D E V E L O P M E N T

**111**

Nacekj6jqhh(

Lkop]h?kà6A?-0O@(

?kqjpnu6QG(

Ldkja6$-3-%111)....Ï(

B]t6jqhh(

DkiaL]ca6jqhh

y

N**Note** This method of applying concurrency is error prone. To implement concurrency in an effective way, it is highly recommended you change the underlying data model and add a Peiaop]il field.

**Securing Services**

Security mechanisms in software applications broadly fall into two categories: authentication and authorization. In basic terms **authentication** is used to verify the user’s supplied credentials against an authentication store. There are various examples of authentication methods such as Integrated Windows, Digest, Basic, and .NET Passport authentication. **Authorization** takes place after authentication and essentially determines the resources to which the user may gain access. Typical roles that are used in a system could be administrators, team leaders, managers, and data operators. Similar to authentication, there are also various authorization options available, such as the out-of-the- box ASP.NET Membership API or even a custom database store that simply associates users against roles.

Authorization and authentication in data services is spread across a collection of four features: inheritance of the host’s authentication model, visibility of resources, interception of data before execution, and service operations. Also, wire- level protection can be made by using SSL. How these features are mapped to authentication and authorization mechanisms is shown in Table 3-7.

**Table 3-7.** *Data Services Security*

**Feature**

**Security Area**

Inheritance of host’s authentication model

Authentication

Resource visibility

Authorization

Intercepting Data

Authorization

Service Operations

Authorization

**Inheritance of Host Authentication**

ADO.NET Data Services doesn’t implement security authentication out of the box. The reason for this design decision was to simplify the model and not introduce yet another security mechanism. As a result, to provide security data services rely on the host provider to implement

**112**

C H A P T E R 3 N A D O . N E T D A T A S E R V I C E S D E V E L O P M E N T

this effect—and this will always be true because a runtime host is always required. The types of hosts that a data service can run in are ASP.NET and an interface that can be used to create a custom WCF host. If the host is running in IIS, the service can utilize one of the authentication models provided such as Basic or Integrated Windows security. This is along with Forms Security, which can be used if the service is run only under the ASP.NET authentication model.

When planning authentication, developers just need to look at how they currently authenticate web services and hook into the same methods. To achieve this, the client assembly exposes an E?naàjpe]ho interface on the @]p]Oanre_a?kjpatp that can be used to point to an object that implements security for the service.

**Resource Visibility**

The primary feature of ADO.NET Data Services is its ability to expose resources to applications using a RESTful interface. A key security feature that must be implemented is the ability to restrict how applications interact with these resources. For example, you may not want to allow applications to browse all the entities in the system. Similarly, you may want to stop applications from deleting reference data that is required by multiple related entities. To achieve this result, ADO.NET Data Services provides resource container–level security that restricts the ability to query, update, and write operations on each entity that is exposed. These rights are outlined in Table 3-8.

**Table 3-8.** *Entity Set–Wide Permissions*

**Resource Container Permission**

**Description**

AjpepuOapNecdpo*=hh

HTTP GET single/multiple, PUT, DELETE, POST

AjpepuOapNecdpo*=hhNa]`

HTTP GET single/multiple

AjpepuOapNecdpo*=hhSnepe

HTTP PUT, POST, DELETE

AjpepuOapNecdpo*Na]Ìqhpelha

HTTP GET single/multiple

AjpepuOapNecdpo*Na]Òejcha

HTTP GET single

AjpepuOapNecdpo*Snepa=llaj`

HTTP POST

AjpepuOapNecdpo*Snepa@ahapa

HTTP DELETE

AjpepuOapNecdpo*SnepaQl`]pa

HTTP PUT

AjpepuOapNecdpo*Jkja

No verb permissions allowed, and not visible in metadata

The entity rights are fairly self explanatory except for the Na]Òejcha permission. This permission provides the ability to stop users from performing browsing operations, which is useful when you have sensitive data that shouldn’t only be returned singularly to an application.

When you first create a data service by default, all resources are locked down. The first action you must take is to grant security access control to your resources in the static Ejepe]hevaOanre_a$% method that is supplied to you. This is achieved by removing the comments in this static method and replacing them with the access rules. To reduce the number of lines of code, it’s possible to grant generic permissions to all entities by specifying &, and then just applying individual permissions to entities that fall outside the norm. The code example in Listing 3-27 shows a service that by default allows full access to all resources. The entities that fall outside this are Lnk`q_p and ?]packnu. The Lnk`q_p entity allows full read

C H A P T E R 3 N A D O . N E T D A T A S E R V I C E S D E V E L O P M E N T

**113**

access. The ?]packnu entity permissions show an example of multiple permissions that can be added together as a bitmask by adding each permission separated by a x. These restrictions are applied to not only the top container level, but also whenever the resources are addressed as part of a larger URL query, for example, when the entity is used as part of a query with an atl]jòperator.

**Listing 3-27.** *Resource Permissions Access Script* j]iaol]_aJknpdSejÒanre_a

w

lq^he__h]ooJknpdSej`@]p]Oanre_a6@]p]Oanre_a8JknpdSejÀjpepeao: w

lq^he_op]pe_rkeÈjepe]hevaOanre_a$E@]p]Oanre_a?kjbecqn]pekj_kjbec%

w

_kjbec*OapAjpepuOap=__aooNqha$&(AjpepuOapNecdpo*=hh%7

_kjbec*OapAjpepuOap=__aooNqha$Lnk`q_p(AjpepuOapNecdpo*=hhNa]`%7

_kjbec*OapAjpepuOap=__aooNqha$?]packneao(AjpepuOapNecdpo*Na]Òejcha xAjpepuOapNecdpo*SnepaQl`]pa%7

y

y

y

The main disadvantages of applying resource visibility in this way are that the visibility is hard- coded against the service and the security is set against a complete entity and not at row level. These deficiencies are addressed by a combination of interceptors and service operations.

Hiding Sensitive Data

The WEcjknaLnklanpeaoY attribute is useful when you want to restrict properties that are shown on the public interface of the entity. This can be specified at the type level and can be used to ignore certain properties from the model altogether that are not to be surfaced. This can be used on a model where only a few properties need to be restricted, and is helpful when you don’t want to super class an entity. An example of how to apply this property is shown in Listing 3-28.

**Listing 3-28.** *Applying the Ignore Propery Attribute* WEcjknaLnklanpeao$Lne_a%Y

lq^he__h]oo=qpkik^eha

w

lq^he_ejp=qpkik^ehaÈwcap7oap7y

lq^he_`kq^haLne_awcap7oap7y

***

y

**114**

C H A P T E R 3 N A D O . N E T D A T A S E R V I C E S D E V E L O P M E N T

**Intercepting Data**

As explained earlier in this chapter, there are two types of interceptors: change and query.

Interceptors provide the ability to inject code before the query or update has been executed against the data model. This is useful when you want to implement either validation logic or row- level security permissions on a per- request basis. A typical security policy that is often required is the ability to restrict users to seeing only their own data. An example of this is on a social bookmarking application, for instance, when you want to restrict authenticated users to seeing only their bookmarks and associated data items.

To implement this restriction, a query interceptor predicate can be used to take the security principle of the HTTP request. Then you can add this principle to the query that is going to be executed. When the predicate has been defined against this resource, it will be executed against it regardless of how the application navigates to the resource, occurring either at the top level or as part of a larger query such as when using the atl]j` query string operator.

The code in Listing 3-29 shows an example of how to do this by taking the security context of the request by adding this to the user’s query. A similar change interceptor can be created to restrict a user’s ability to only be capable of changing their own data.

**Listing 3-29.** *Restricting User Data Returned* WMqanuEjpan_alpkn$Qoano%Y

lq^he_Atlnaooekj8Bqj_8Qoan(^kkh::KjMqanuejcQoano$%

w

napqnjq9:q*QoanJ]ia99Dppl?kjpatp*?qnnajp*Qoan*Eàjpepu*J]ia7

y

**Service Operations**

The final part of the security features is service operations. As outlined earlier in this chapter, service operations provide the ability to run arbitrary logic that doesn’t map in a one- one relationship to the model being surfaced. In the context of security, this feature is useful because it provides the client application with a way of running some security validation logic that might be required before making any requests. Also, a potentially useful security feature of the service operation is that you can decorate it with a *WOejchaNaoqhpY* attribute. This means that the service operation will always return just one entity and not a collection or feed of entities. The effect is to essentially prevent users from “browsing” your data.

All service operations are treated like resources and are locked down by default. A permission must be given to the service so that it can be executed; available permissions are shown in Table 3-9.

**Table 3-9.** *Service Operation Security Restrictions* **Permission**

**Restriction**

Oanre_aKlan]pekjNecdpo*=hh

HTTP GET single/multiple, PUT, DELETE, POST

Oanre_aKlan]pekjNecdpo*=hhNa]`

HTTP GET single/multiple

Oanre_aKlan]pekjNecdpo*Na]Ìqhpelha

HTTP GET multiple

Oanre_aKlan]pekjNecdpo*Na]Òejcha

HTTP GET single

Oanre_aKlan]pekjNecdpo*Jkja

No verb permissions allowed, and not visible in metadata

C H A P T E R 3 N A D O . N E T D A T A S E R V I C E S D E V E L O P M E N T

**115**

The code in Listing 3-30 shows how to assign permissions to a service operation.

**Listing 3-30.** *Service Operations Access Permissions* j]iaol]_aJknpdSejÒanre_a

w

lq^he__h]ooJknpdSej`@]p]Oanre_a6@]p]Oanre_a8JknpdSejÀjpepeao: w

lq^he_op]pe_rkeÈjepe]hevaOanre_a$E@]p]Oanre_a?kjbecqn]pekj_kjbec%

w

_kjbec*OapOanre_aKlan]pekj=__aooNqha$Oa_qnepuR]hè]pekj(

Oanre_aKlan]pekjNecdpo*=hh%7

y

y

y

**Error Handling Support**

ADO.NET Data Services provides error handling support that allows the capture and throwing of business errors back to the client. A data service could fail for a variety of reasons that generally fall into two categories: unhandled and handled errors. A handled error could be a validation rule failure on a change interceptor. In this case the error is captured and handled appropriately without throwing a nondescriptive error. Unhandled errors are something that happen unexpectedly, for example, a security error when accessing resources, a database key violation, code issue, and so forth. In this case the full error and stack are thrown back to the client.

When throwing exceptions back to the client, they should always be of type

@]p]Oanre_aAt_alpekj. The @]p]Oanre_aAt_alpekj type allows the exception to be mapped to a HTTP status code along with a human- readable error description, which keeps the process within the RESTful programming world. In addition, using the @]p]Oanre_aAt_alpekj type allows the data service host to serialize the public properties of this exception so that a structured error can appear back on the client.

Now follows advice on the best way to code your solution using the two categories of errors, handled and unhandled.

**Handled Exception**

In the case of an exception that you can handle, you must simply throw the appropriate exception as a @]p]Oanre_aAt_alpekj. Listing 3-31 shows an example of a validation exception that is thrown back to the caller when a product category is incorrectly formatted. Typically, you would throw a validation exception when adding rules to a change interceptor.

**116**

C H A P T E R 3 N A D O . N E T D A T A S E R V I C E S D E V E L O P M E N T

**Listing 3-31.** *Validating a Product Category*

W?d]jcaEjpan_alpkn$?]packneao%Y

lq^he_rkèKj?d]jca?]packneao$?]packneao_(Ql`]paKlan]pekjoklo%

w

eb$klo99Na_aeraAjpepuKlan]pekj*Ejoanpxx

klo99Na_aeraAjpepuKlan]pekj*Ql`]pa%

w

++oejchaskn`(jkol]_ao

eb$_*?]packnuJ]ia*Oq^opnejc$_*?]packnuJ]ia*Hajcpd(-%99O%

w

pdnksjas@]p]Oanre_aAt_alpekj$0,,(

?]packnuj]iaoiqopjkpaj`sepdo%7

y

y

**Unhandled Exception**

There are two types of unhandled exceptions that must be caught: unhandled exceptions occurring before the service is initialized and afterward. To handle exceptions that happen after the service is initialized, you must override the D]j`haAt_alpekj method in the data service class. Within this method you must test the ]ncoat_alpekj parameter for a type of exception and then replace this with the @]p]Oanre_aAt_alpekj, which is then thrown to the caller. This method is always called regardless of whether there is a handled or unhandled exception, so it’s also a useful place to put tracing code. Listing 3-32 shows the D]j`haAt_alpekj method handling a SQL exception that has been surfaced.

**Listing 3-32.** *Overriding the HandleException Method* lq^he_kranneàrkèD]j`haAt_alpekj$D]j`haAt_alpekj=nco]nco%

w

eb$]nco*At_alpekjeoOmhAt_alpekj%

w

OmhAt_alpekja9$OmhAt_alpekj%]nco*At_alpekj7

eb$a*Jqi^an99103%

w

]nco*At_alpekj9jas@]p]Oanre_aAt_alpekj$0,,(

Lnei]nuGauOMHAnnkn(

@qlhe_]paLnei]nuGauo]najkp]hhksà

Îaj)QOÏ(

a%7

y

ahoa

C H A P T E R 3 N A D O . N E T D A T A S E R V I C E S D E V E L O P M E N T

**117**

w

]nco*At_alpekj9jas@]p]Oanre_aAt_alpekj$0,,(

OMHAnnkn?kà6'a*Jqi^an(

@]p]okqn_aannkn(

"aj)QO"(

a%7

y

y

y

The second type of unhandled exception occurs when the service hasn’t been initialized.

These types of exceptions normally happen during development. Unfortunately, because data services don’t show any of the stack trace when this happens, you will only be faced with a request error with no further information. This is OK in a production environment, but in a development environment you need to see more. To enable these errors to surface, we must add a service behavior to WCF that allows exceptions to be thrown with the full trace. This is achieved by adding the WOanre_a>ad]reknY attribute to the data service class as shown in Listing 3-33 or by adding this to the sa^*_kjbec file as shown in Listing 3-34.

**Listing 3-33.** *Enabling IncludeExceptionDetailsInFaults from Code* WOuopai*Oanre_aIkàh*Oanre_a>ad]rekn$Ej_hqàAt_alpekj@ap]ehEjB]qhpo9pnqa%Y

lq^he__h]ooJknpdsej`6@]p]Oanre_a8JknpdsejÀjpepeao:

**Listing 3-34.** *Enabling IncludeExceptionDetailsInFaults from the Config File* 8ouopai*oanre_aIkàh:

8oanre_ao:

8oanre_aj]ia9Oanre_aJ]iaol]_a*Oanre_a?h]ooJ]ia^ad]rekn?kjbecqn]pekj 9@a^qcAj]^hà:

8+oanre_a:

8+oanre_ao:

8^ad]rekno:

8oanre_a>ad]rekno:

8^ad]reknj]ia9@a^qcAj]^hà:

8oanre_a@a^qcej_hqàAt_alpekj@ap]ehEjB]qhpo9pnqa+:

8+^ad]rekn:

8+oanre_a>ad]rekno:

8+^ad]rekno:

8oanre_aDkopejcAjrenkjiajp]olJap?kil]pe^ehepuAj]^hà9pnqa+: 8+ouopai*oanre_aIkàh:

During development we can also switch the service on to throw detailed errors by including _kjbec*qoaRan^koaAnnkno9pnqa in the Ejepe]hevaOanre_a$% static method. For further advice on some debugging best practices, please read the MSDN forum post at dppl6++bknqio*

ie_nkokbp*_ki+IO@J+OdksLkop*]olt;LkopE@9/3.,44/"OepaE@9-, which outlines ways to debug a data service by checking the Sa^At_alpekj*Naolkjoa to detect errors in the client and also using Fiddler to capture the errors from the data service.

**118**

C H A P T E R 3 N A D O . N E T D A T A S E R V I C E S D E V E L O P M E N T

**HTTP Status Code Mapping**

Table 3-10 lists some of the most common HTTP client error status codes and a suggestion of when these should be used. The HTTP status code should convey the exception without looking at the exception text.

**Table 3-10.** *HTTP Status Code Exception Mapping* **Status Code**

**Description**

**Type of Exception**

400

Bad request

This indicates a validation error or business rule failure.

401

Unauthorized

The request is made on a resource that exists but fails security permissions. This could be for role- based security type permissions.

404

Not found

This is returned when a entity is requested but doesn’t

exist on the service.

405

Method not allowed

This is returned if a request is made on an entity and

isn’t allowed (e.g., a POST is made when the entity is

read- only).

413

Request entity too large

This is returned when a request is posted that exceeds the maximum message size allowed.

**Summary**

This chapter provides a practical overview of the additional features of ADO.NET Data Services and how easy it is for a client to consume these services. The client library shown in this chapter provides a layer of abstraction on top of RESTful queries. This enables developers to work with data service endpoints using .NET objects, properties, and methods that they are used to. In later chapters, we will dive further into these features and how they can be used on both greenfield and existing projects.

P A R T 2

ADO.NET Data Services

in the Real World

**When a new technology arrives, developers spend time getting to grips with what the technology is for. After the technology is understood to some degree, the next big question the** **gets asked is “How does this affect my world?”**

**What does your enterprise look like? The vast majority of enterprises will contain a certain** **amount of legacy software. The term “legacy” does not necessarily mean old software, but** **software tends to “go off” a little like food, as business needs evolve. Therefore, unless** **the architecture of the enterprise is continually monitored and maintained, it is easy to end** **up with a maintenance headache, or worse still development paralysis, as the business** **begins to fear changing the legacy it has created.**

**Not everything about having a brown field enterprise with legacy software is bad. Legacy** **systems may be built on older technology, but that does not mean they are poorly designed.**

**And a well-designed legacy system can have valuable assets that you may well want to** **evolve rather than replace. This way, you keep what is good about your investment, but** **you are not locked into the limitations of an aging technology.**

**To evolve a brown field enterprise to get the benefits of a new technology such as ADO.**

**NET Data Services, you must step beyond understanding how to apply the new technology** **and think about how your existing assets can be integrated with it. This evolution in your** **enterprise will ensure that your enterprise architecture remains lean, and that the legacy** **never becomes a dictator to your business.**

C H A P T E R 4

Exposing Existing WCF SOAP

Services and .NET APIs Through

ADO.NET Data Services

**T**he reality many enterprises will face when considering adopting ADO.NET Data Services is how to implement this new technology alongside their existing services and components.

Unless important reasons exist to start from scratch, many will need to make use of their current investments in the .NET technology stack and the SOAP- based services they have built over the last few years. There can be little business justification in tearing down a working set of existing services just to create RESTful APIs. Indeed, many enterprises will have external clients who consume their SOAP services and cannot be forced to change to a RESTful world.

Alternatively, such enterprises may need to expose some or all of their existing services to some clients through SOAP because they rely on WS- * policies for measures such as security.

This chapter will cover one such scenario and discuss the measures that architects could take in order to preserve existing investments while benefiting from adding RESTful services to their enterprises. The current architecture in any enterprise is unique and is unlikely to match this example exactly, but some of the patterns used here are commonplace, and the chapter provides commentary throughout to describe some alternative scenarios.

**121**

**122**

C H A P T E R 4 N EXPOSING EXISTING WCF SOAP SERVICES AND .NET APIS THROUGH ADO.NET DATA SERVICES

**The Legacy Customer Service**

The example service used throughout the rest of this chapter is a customer service. This service has been prebuilt to represent a legacy SOAP service that will then be adapted through exercises to add an ADO.NET data service endpoint to the service offering. The legacy customer service would be used in a typical enterprise to manage customer information. This chapter will describe some example drivers for adding a REST endpoint to the existing service using ADO.NET Data Services.

N**Note** In reality, a customer service would be quite a complex undertaking, possibly incorporating integration into a CRM. This example service has been extremely simplified to include only four service operations with a simple customer entity. However, this example shows many common patterns associated with a request-reply- based SOAP service.

The customer service was built on top of the customer application. When the customer application was designed, the architect chose to store the customer data using SQL Server 2005.

He built a strongly typed data access layer (DAL) using ADO.NET, executing stored procedures against the @^?kii]jòbject for all methods (using parameters that match those of the stored procedures) and additionally using the @^@]p]Na]àn object for methods that needed to read multiple rows from a SQL result set. The architect chose to encapsulate all the business logic (such as validation) of the application in a business logic layer. He used a Data Transfer Object (DTO) pattern to pass strongly typed entity objects from the presentation layer, through the business layer, and into the data access layer and vice versa.

N**Note** The Data Transfer Object pattern separates out entities from business logic. Entity objects provide an object- oriented representation of the information with no business logic encapsulated. Entity objects are therefore the common currency in the application between the data access layer, business layer, and presentation layer.

The resulting architecture of the application is shown in Figure 4-1.

C H A P T E R 4 N EXPOSING EXISTING WCF SOAP SERVICES AND .NET APIS THROUGH ADO.NET DATA SERVICES

**123**

Business Process Layer

CustomerProcess

Data Access Layer

Entities

CustomerModel

CustomerData

SQL Stored Procedure

Database

**Figure 4-1.** *Customer application architecture* As the company grew, it realized that it needed to expose some functionality from the customer application as a service to third- party businesses, enabling the company to directly register new customers and retrieve this customer information. To do this, the architect chose to wrap the application’s business logic layer with a service layer using WCF hosted in IIS 6.0.

N**Note** IIS is the host of choice for most web services because it provides process resilience to a service host, meaning that the host will recycle after a failure (such as an exception). In addition, IIS provides security for the host, as well as enabling access to features within ASP.NET (if enabled). While the production service would normally be hosted in IIS, it is common practice for WCF services to use other hosts during development for convenience. Visual Studio provides a built- in Web Development Server to host web sites under development. This provides a lightweight web server with access to all the features of ASP.NET like IIS.

They designed data contracts to communicate data through the service contract and translated data contracts to Data Transfer Objects in the service implementation (to enable the business logic layer of the application to be reused). They used a SOAP- based >]oe_Dppl>ejèjc because they did not foresee at that point a need to apply any WS- * policies to the service. The resulting architecture of the service is shown in Figure 4-2.

**124**

C H A P T E R 4 N EXPOSING EXISTING WCF SOAP SERVICES AND .NET APIS THROUGH ADO.NET DATA SERVICES

ServiceHost<T>

Service Contracts

ICustomerManagement

Service Implementation

Customer

Data Contracts

CustomerManagement

Business Process Layer

CustomerProcess

Data Access Layer

Entities

CustomerModel

CustomerData

SQL Stored Procedure

Database

**Figure 4-2.** *Customer service implemented using WCF with SOAP*

N**Note** This service is a typical WCF SOAP- based service that follows the architectural guidance of Microsoft’s Patterns & Practices group. You could create a SOAP service quickly using the Service Factory pattern, available at dppl6++iòj*ie_nkokbp*_ki+aj)qo+he^n]nu+^^5/--43*]opx.

**EXERCISE 4- 1: EXAMINING THE LEGACY CUSTOMER SERVICE SOLUTION**

The steps in this exercise take you through the legacy customer service solution, implemented as a WCF SOAP service using the architecture detailed previously. The code for this exercise can be downloaded from the Apress web site (dppl6++sss*]lnaoo*_ki+^kkg+okqn_a_kà), and the solution targets .NET Framework 3.5 and Visual Studio 2008\. In reality, a legacy solution such as this would most likely have been built .NET 3.0, but to save time in future exercises and for clarity, this solution is built using C# 3.0 and employs features such as LINQ to simplify the code as much as possible.

![Image 22](index-131_1.jpg)

C H A P T E R 4 N EXPOSING EXISTING WCF SOAP SERVICES AND .NET APIS THROUGH ADO.NET DATA SERVICES

**125**

1\. Using Visual Studio 2008, open the solution named =lnaoo*@]p]*Oanre_ao*?qopkianOanre_a*ohj from the folder named ?qopkianOanre_aAtan_eoa0-. This folder contains all the code and the database for the customer service solution before ADO.NET Data Services is applied to create a REST- based endpoint.

2\. When the solution opens, examine Solution Explorer to see how the solution has been structured, as shown in Figure 4-3\. The application layers are contained in the >qoejaoo?kilkjajpo and @]p]=__aooH]uan folders. The WCF service (including the service’s host) is contained in the Oanre_a folder, and a test client console application is contained in the ?heajp folder.

**Figure 4-3.** *Structure of the customer service solution* 3\. Expand the service host web site (=lnaoo*@]p]*Oanre_ao*?qopkianOanre_a*Dkop). The host project contains the service host file named ?qopkian*or_ and a sa^*_kjbec file. It also contains the customer database in the =ll[@]p] folder (implemented as a SQL Server 2005 Express database). Open the =ll[@]p]

folder, right- click the ?qopkiano*ìb database file, and select Open. The ?qopkiano database will open in Visual Studio’s Server Explorer window. Right- click the ?qopkian table and choose Show Table Data. The

?qopkian table data returned is shown in Figure 4-4.

![Image 23](index-132_1.jpg)

![Image 24](index-132_2.jpg)

**126**

C H A P T E R 4 N EXPOSING EXISTING WCF SOAP SERVICES AND .NET APIS THROUGH ADO.NET DATA SERVICES

**Figure 4-4.** *Customer information stored in the Customer table* 4\. From the host web site, open the sa^*_kjbec file and scroll down to the section of the file called ouopai*

oanre_aIkàh to see how the WCF service has been configured using >]oe_Dppl>ejèjc (basic profile SOAP service). Open the ?qopkian*or_ file to see the 8!<Oanre_aDkop!: page declaration, which points to the =lnaoo*@]p]*Oanre_ao*?qopkianOanre_a*Oanre_aEilhaiajp]pekj*?qopkianI]j]caiajp class to implement the service contract’s functionality. Right- click the ?qopkian*or_ file and choose View In Browser. Because service metadata is enabled, when the browser window opens you should see the web page shown in Figure 4-5.

**Figure 4-5.** *Viewing the customer service metadata*

![Image 25](index-133_1.jpg)

C H A P T E R 4 N EXPOSING EXISTING WCF SOAP SERVICES AND .NET APIS THROUGH ADO.NET DATA SERVICES

**127**

5\. Note the port number that your localhost is using (the port number in Figure 4-5 is 1478), as the client will need to call the service endpoint at this address (we will build a client in Exercise 4- 3). In Solution Explorer, select the client project and view the client’s ]ll*_kjbec file to check that the endpoint’s address matches the service’s address you browsed to previously and change it if necessary. With the client project selected, from the Debug menu choose Start without debugging. The application will run, and you should see the output from the console shown in Figure 4-6.

**Figure 4-6.** *Output from the test client making several calls to the SOAP customer service* 6\. The test client makes three calls against the customer service. The first service call executes the Cap?qopkian>uÈ service operation for customer id 1, returning the customer Simon Evans. The second service call executes the Cap?qopkiano>uH]opj]ia service operation for last names containing the text Smith (two results are returned). The final service call executes the Lanoeop?qopkian service operation, inserting a new customer into the ?qopkian table through the application’s business logic.

Check the ?qopkian table in the database to see the new customer record inserted.

**128**

C H A P T E R 4 N EXPOSING EXISTING WCF SOAP SERVICES AND .NET APIS THROUGH ADO.NET DATA SERVICES

**Drivers for REST Support in the Customer Service**

After the successful implementation of the SOAP- based customer service for third- party businesses, the company decided it wanted to provide its customers with self- service functionality over the Internet. The architect looked at the existing service and realized that it currently did not provide all the functionality needed for the self- service web site. Upon further investiga-tion, the architect decided that ADO.NET Data Services best suited the new functionality: the self- service web site would enable users to search for their customer records using a wide array of query parameters, and the web site being developed could then more easily support a richer user experience because the new service endpoint could use JSON- formatted messages, which are more suited to AJAX development scenarios.

N**Note** JSON was described in Chapter 1, and for more information on developing AJAX- enabled web sites to consume ADO.NET Data Services, please refer to Chapter 5.

This new service endpoint could also be exploited in the future for third parties who would prefer to communicate using a RESTful API instead of the existing SOAP- based service. However, adding REST support would need to be done without duplicating data access or business rules to ensure that the architecture remained maintainable to support both service endpoints and the client web site.

**Refactoring the Customer Service for ADO.NET Data Services** SOAP-based services expose service operations, which are the “verbs” of what a service can do; this is a fundamentally different architectural approach to the “noun” based design of RESTful services. This means the ability to reuse large parts of any existing SOAP service stack will be limited, and so it is with our legacy customer service.

The first place to look at reuse is the database and data access layer. Clearly, the database itself is fit for our new data service, but the legacy service’s use of stored procedures does not fit with making the data queryable via the service URI, because stored procedures normally encapsulate the specific SQL to be executed against a database. Therefore, each stored procedure executes a single set- based operation. Dynamic SQL, which executes a string of SQL against the database, enables more flexible querying of the database. Replacing the stored procedures for dynamic SQL

therefore means great changes will be needed to the existing data access layer to support the continued running of the SOAP service without duplicating code and creating a maintenance problem for future developers.

While it’s not possible for a procedural- based data access layer to be used in an openly queryable service, it is possible for the procedural SOAP service to use a queryable data access layer under the covers. Thus the solution here is to create a new queryable data layer in the existing architecture that is **below** the existing procedural DAL. This means that the existing DAL can be refactored to consume the new queryable data layer instead of stored procedures.

C H A P T E R 4 N EXPOSING EXISTING WCF SOAP SERVICES AND .NET APIS THROUGH ADO.NET DATA SERVICES

**129**

**THE CASE FOR DYNAMIC SQL OVER STORED PROCEDURES**

Any move away from applications running stored procedures to dynamic SQL will likely concern database administrators, particularly when we are suggesting putting the client in more control over what SQL is executed against the server.

One common concern will be security. First, how can administrators protect against SQL injection attacks? These are handled by both LINQ to SQL and the Entity Framework, so they are not possible. Additionally, DBAs may use stored procedures as a method of securing access to the database tables. This issue can be solved by writing a view over each table in the database.

Another issue many administrators may raise when refactoring away from stored procedures is that if they have SQL encapsulated that works perfectly well, why throw away perfectly good code? The answer here is that these procedures do not meet the requirements of a queryable service, so if administrators are using dynamic SQL for these purposes, they may as well reuse it for all purposes for the sake of maintainability. Of course, the cost here will be in retesting the legacy application, but this may well be a price worth paying going forward.

The new queryable data layer could be implemented using either the ADO.NET Entity Framework or LINQ to SQL, as both implement the EMqanu]^ha8P: interface that data services need to consume. The main differences between the two implementations are as follows: s 4HE%NTITY&RAMEWORKPROVIDESACONCEPTUALMODELANDMAPPINGLAYERTOTRANSFORM

the structural (database) model into entities, whereas LINQ to SQL exposes the structural model as entities.

s 4HE%NTITY&RAMEWORKIMPLEMENTSTHEEQl`]pa]^ha interface, whereas LINQ to SQL

does not (although the EQl`]pa]^ha interface can be implemented by hand). Without an implementation of the EQl`]pa]^ha interface, it is not possible for ADO.NET Data Services to process inserts, updates, or deletes against the database.

For our service, the structural model exposed by the database is sufficient to be exposed by the service endpoint, although we still need insert and update functionality, which requires implementation of EQl`]pa]^ha. Therefore, we would normally choose the Entity Framework for this scenario. However, to provide a single example of using LINQ to SQL in this book, and also describe how to implement the EQl`]pa]^ha interface, this chapter will implement the new queryable data access layer using LINQ to SQL. Figure 4-7 illustrates the changes made to existing SOAP services architecture to accommodate a queryable data access layer.

**130**

C H A P T E R 4 N EXPOSING EXISTING WCF SOAP SERVICES AND .NET APIS THROUGH ADO.NET DATA SERVICES

ServiceHost<T>

Service Contracts

ICustomerManagement

Service Implementation

Customer

Data Contracts

CustomerManagement

Business Process Layer

CustomerProcess

Entities

Data Access Layer

CustomerModel

CustomerData

Queryable Data Layer

CustomerDataContext

SQL

Database

**Figure 4-7.** *Existing customer service with refactored data access layer* **EXERCISE 4- 2: REFACTORING THE CUSTOMER SERVICE DATA ACCESS LAYER**

In this exercise, we will take the legacy customer service and refactor the service’s data access layer so that we can later on add a data service endpoint onto the customer service architecture. The resultant code for this exercise can be downloaded from the Apress site (dppl6++sss*]lnaoo*_ki+^kkg+okqn_a_kà). You’ll find it within the folder named ?qopkianOanre_a@qnejc.

![Image 26](index-137_1.jpg)

C H A P T E R 4 N EXPOSING EXISTING WCF SOAP SERVICES AND .NET APIS THROUGH ADO.NET DATA SERVICES

**131**

1\. With the solution from Exercise 4- 1 open, right- click the @]p]=__aooH]uan folder and select Add ¢

New Project from the menu. Select the Class Library project template, name the project =lnaoo*@]p]*

Oanre_ao*?qopkianOanre_a*@]p]*Hejm, and click KG. Delete the ?h]oo-*_o file within the newly created project.

2.

Right-click

the

Nabanaj_ao folder and add a reference to the .NET component named Ouopai*@]p]*

Hejm. This is the component that contains the LINQ to SQL subsystem.

3\. Right-click the project file and select Add ¢ New Item. Choose the LINQ to SQL Classes item template and name the file ?qopkian@]p]^]oa*`^ih.

4\. Open the Server Explorer window. If the ?qopkian*ìb database does not already exist in your list of data connections, open the database contained within the =ll[@]p] folder of the service host web site.

5.

Expand

the

P]^hao folder under the ?qopkian database, select the ?qopkian, O]hqp]pekj, and Cajàn tables from the list, and drag them into the design surface. The designer autogenerates LINQ to SQL database classes as shown in Figure 4-8\. In Solution Explorer, notice that two files are autogenerated under the

?qopkian@]p]^]oa*`^ih file. If you open the ?qopkian@]p]^]oa*àoecjan*_o file, you can read all the autogenerated code that has been created by adding the tables to the design surface.

**Figure 4-8.** *The customer database tables shown in the LINQ to SQL designer* 6.

Select

the

CajànÈ property from the ?qopkian table. By default LINQ to SQL will set this property’s type to ?d]n (because the database table is typed as ?d]n). Change this type to be of type opnejc, which matches the type on the service’s original entity model. By changing the type in the data context here, we don’t need to cast the ?d]n to a string in our own data access code.

**132**

C H A P T E R 4 N EXPOSING EXISTING WCF SOAP SERVICES AND .NET APIS THROUGH ADO.NET DATA SERVICES

7\. Open the autogenerated ]ll*_kjbec file from Solution Explorer and copy the connection string element (beginning with 8]``***). Paste this connection string into the 8_kjja_pekjOpnejco: section of the sa^*_kjbec file of the service host web site.

8\. Check the LINQ to SQL project builds and then add a project reference to it from the old =lnaoo*@]p]*

Oanre_ao*?qopkianOanre_a*@]p] project. Additionally, add a .NET component reference to the Ouopai*

@]p]*Hejm component to the old data access layer class library. Open the ?qopkian@]p] class from this project. This class contains the legacy ADO.NET code to call the old database stored procedures.

9\. In this class, add qoejc=lnaoo*@]p]*Oanre_ao*?qopkianOanre_a*@]p]*Hejm7 underneath the existing qoejc declarations so that you can use your newly created LINQ to SQL classes from your old

?qopkian@]p] class.

10\. Refactor the four data access methods (Cap, Cap>uH]opj]ia, =``, and Ql`]pa) in the ?qopkian@]p]

class so they read as shown in Listing 4-1\. These refactored methods now make LINQ to SQL calls through the new LINQ data layer, generating dynamic SQL on the fly.

**Listing 4-1.** *The Refactored Code for the CustomerData Class* qoejcOuopai7

qoejcOuopai*?khha_pekjo*Cajane_7

qoejcOuopai*@]p]7

qoejcOuopai*@]p]*?kiikj7

qoejcOuopai*Hejm7

qoejc=lnaoo*@]p]*Oanre_ao*?qopkianOanre_a*>qoejaooAjpepeao7

qoejc=lnaoo*@]p]*Oanre_ao*?qopkianOanre_a*@]p]*Hejm7

j]iaol]_a=lnaoo*@]p]*Oanre_ao*?qopkianOanre_a*@]p]

w

+++8oqii]nu:

+++Pda_qopkian`]p]]__aooh]uan*

+++8+oqii]nu:

lq^he__h]oo?qopkian@]p]

w

lner]pa?qopkian@]p]^]oa@]p]?kjpatp`]p]^]oa7

lq^he_?qopkian@]p]$%

w

`]p]^]oa9jas?qopkian@]p]^]oa@]p]?kjpatp$%7

y

+++8oqii]nu:

+++Capopdaola_ebeà_qopkianè*

+++8+oqii]nu:

+++8l]n]ij]ia9_qopkianÈ:Pda_qopkianè*8+l]n]i:

+++8napqnjo:8+napqnjo:

lq^he_?qopkianIkàhCap$ejp_qopkianÈ%

w

?qopkianIkàh_qopkian9$bnki_ej`]p]^]oa*?qopkiano

sdana_*?qopkianÈ99_qopkianÈ

C H A P T E R 4 N EXPOSING EXISTING WCF SOAP SERVICES AND .NET APIS THROUGH ADO.NET DATA SERVICES

**133**

oaha_pjas?qopkianIkàh

w

È9_*?qopkianÈ(

BenopJ]ia9_*BenopJ]ia(

H]opJ]ia9_*H]opJ]ia(

@]paKb>enpd9_*@]paKb>enpd(

Cajàn9jasCajànIkàh

w

È9_*Cajàn*CajànÈ*PkOpnejc$%(

J]ia9_*Cajàn*CajànJ]ia

y(

O]hqp]pekj9jasO]hqp]pekjIkàh

w

È9_*O]hqp]pekj*O]hqp]pekjÈ(

@ao_nelpekj9_*O]hqp]pekj*

O]hqp]pekj@ao_nelpekj

y

y%*BenopKn@ab]qhp$%7

napqnj_qopkian7

y

+++8oqii]nu:

+++Capopda_qopkiano^uh]opj]ia*

+++8+oqii]nu:

+++8l]n]ij]ia9h]opj]ia:Pdah]opj]ia*8+l]n]i:

+++8napqnjo:8+napqnjo:

lq^he_Heop8?qopkianIkàh:Cap>uH]opj]ia$opnejch]opj]ia%

w

Heop8?qopkianIkàh:_qopkiano9$bnki_ej`]p]^]oa*?qopkiano

sdana_*H]opJ]ia*?kjp]ejo$h]opj]ia%

oaha_pjas?qopkianIkàh

w

È9_*?qopkianÈ(

BenopJ]ia9_*BenopJ]ia(

H]opJ]ia9_*H]opJ]ia(

@]paKb>enpd9_*@]paKb>enpd(

Cajàn9jasCajànIkàh

w

È9_*Cajàn*

CajànÈ*PkOpnejc$%(

J]ia9_*Cajàn*CajànJ]ia

y(

O]hqp]pekj9

jasO]hqp]pekjIkàh

w

È9_*O]hqp]pekj*

**134**

C H A P T E R 4 N EXPOSING EXISTING WCF SOAP SERVICES AND .NET APIS THROUGH ADO.NET DATA SERVICES

O]hqp]pekjÈ(

@ao_nelpekj9_*O]hqp]pekj*

O]hqp]pekj@ao_nelpekj

y

y%*PkHeop$%7

napqnj_qopkiano7

y

+++8oqii]nu:

+++=`òpdaola_ebeà_qopkian*

+++8+oqii]nu:

+++8l]n]ij]ia9_qopkian:Pda_qopkian*8+l]n]i:

lq^he_rkè=``$?qopkianIkàh_qopkian%

w

?qopkian_9jas?qopkian

w

BenopJ]ia9_qopkian*BenopJ]ia(

H]opJ]ia9_qopkian*H]opJ]ia(

@]paKb>enpd9_qopkian*@]paKb>enpd(

CajànÈ9_qopkian*Cajàn*È(

O]hqp]pekjÈ9_qopkian*O]hqp]pekj*È

y7

`]p]^]oa*?qopkiano*EjoanpKjOq^iep$_%7

`]p]^]oa*Oq^iep?d]jcao$%7

_qopkian*È9_*?qopkianÈ7

y

+++8oqii]nu:

+++Ql`]paopdaola_ebeà_qopkian*

+++8+oqii]nu:

+++8l]n]ij]ia9_qopkian:Pda_qopkian*8+l]n]i:

lq^he_rkèQl`]pa$?qopkianIkàh_qopkian%

w

?qopkian_9`]p]^]oa*?qopkiano*

Sdana$_qop9:_qopkian*È99_qop*?qopkianÈ%*BenopKn@ab]qhp$%7

eb$_9jqhh%

w

_*BenopJ]ia9_qopkian*BenopJ]ia7

_*H]opJ]ia9_qopkian*H]opJ]ia7

_*@]paKb>enpd9_qopkian*@]paKb>enpd7

_*CajànÈ9_qopkian*Cajàn*È7

_*O]hqp]pekjÈ9_qopkian*O]hqp]pekj*È7

y

C H A P T E R 4 N EXPOSING EXISTING WCF SOAP SERVICES AND .NET APIS THROUGH ADO.NET DATA SERVICES

**135**

`]p]^]oa*Oq^iep?d]jcao$%7

y

y

y

11\. Build the project. Ensure that the service host is running in the Web Development Server by browsing to the

?qopkian*or_ file. Rerun the test console application. The application should run with the same results as before, proving the refactoring task has been successful.

12\. Delete the old stored procedures (Cap?qopkian>uÈ, Cap?qopkian>uH]opJ]ia, Ejoanp?qopkian, and Ql`]pa?qopkian), and the @]p]=__aoo>]oa*_o, @]p]Dahlan*_o, and AjpepuI]llan*_o classes, which are now redundant with the solution (these classes are helper classes for making ADO.NET calls).

**Adding an ADO.NET Data Service Endpoint to the Refactored** **Service**

With the SOAP endpoint now consuming a data layer that implements the EMqanu]^ha8P: interface, attention can now be focused on building the data service endpoint. Exposing a data service that consumes a LINQ to SQL @]p]?kjpatp is fairly trivial for the read (queryable) functionality, but requires additional work to implement the create, update, and delete functionality. This is because LINQ to SQL does not implement the EQl`]pa]^ha interface out of the box. Therefore, implementing the data service will be split over two exercises: first, creating a read- only endpoint, and second, implementing the EQl`]p]^ha interface to provide write functionality.

To keep the component architecture for the new endpoint consistent with the existing SOAP endpoint, we will place the data service implementation (the @]p]Oanre_a8P: class) in the same assembly as the SOAP service implementation class (the ?qopkianI]j]caiajp class), and point the service host to the implementation in this assembly.

**EXERCISE 4- 3: ADDING AN ADO.NET DATA SERVICE ENDPOINT TO THE**

**CUSTOMER SERVICE**

In this exercise, you will add an ADO.NET data service endpoint to the refactored customer service completed in the previous exercise to expose the customer data as a queryable (read- only) data service. You will additionally create a new test client console application to make calls into the data service that mirror those made from the SOAP test client. The resulting code for this exercise can be downloaded from the Apress site (dppl6++sss*]lnaoo*_ki+

^kkg+okqn_a_kà).

1\. Open the solution created in Exercise 4- 2\. Right- click the service host web site (=lnaoo*@]p]*Oanre_ao*

?qopkianOanre_a*Dkop) and choose Add New Item. Select the ADO.NET Data Service item template and name the service file ?qopkian@]p]Oanre_a*or_. Visual Studio will create two files, the host for the service (?qopkian@]p]Oanre_a*or_) and the service implementation, which is automatically generated in the =ll[?kà folder of the service host.

2\. For consistency in our architecture (and the fact that we need to reference the original business entities), we are going to place the service implementation of our data service into the existing service implementation project. Drag the ?qopkian@]p]Oanre_a*_o file from the =ll[?kà folder and drop it into the existing service implementation project (=lnaoo*@]p]*Oanre_ao*?qopkianOanre_a*Oanre_aEilhaiajp]pekj).

**136**

C H A P T E R 4 N EXPOSING EXISTING WCF SOAP SERVICES AND .NET APIS THROUGH ADO.NET DATA SERVICES

3\. Add three .NET component references into the service implementation project for Ouopai*@]p]*Hejm, Ouopai*@]p]*Oanre_ao, and Ouopai*Oanre_aIkàh*Sa^. These references are for LINQ to SQL, ADO.NET Data Services, and the WCF web subsystem, respectively.

4.

With

the

?qopkian@]p]Oanre_a*_o file open, select the entire ?qopkian@]p]Oanre_a class, right- click, and choose Surround With ¢ namespace. A namespace code block will be created around the service implementation. Change the namespace to =lnaoo*@]p]*Oanre_ao*?qopkianOanre_a*

Oanre_aEilhaiajp]pekj, which is the root namespace of the service implementation assembly.

5\. Open the generated ?qopkian@]p]Oanre_a*or_ file and change the text in the Oanre_a attribute to

=lnaoo*@]p]*Oanre_ao*?qopkianOanre_a*Oanre_aEilhaiajp]pekj*?qopkian@]p]Oanre_a.

This points the service host file for our data service endpoint to the ?qopkian@]p]Oanre_a in our service implementation project (already referenced by the web site).

6.

Delete

the

=ll[?kà directory as our service implementation is contained in a different project.

7\. Add a project reference in the service implementation project to the =lnaoo*@]p]*Oanre_ao*?qopkian*

@]p]*Hejm project, which contains your queryable LINQ to SQL layer. At the top of the ?qopkian@]p]Oanre_a*

_o file, add qoejc=lnaoo*@]p]*Oanre_ao*?qopkianOanre_a*@]p]*Hejm7 to the list of declarations there.

8.

Find

the

PK@K comment at the top of the ?qopkian@]p]Oanre_a class and replace this comment block with ?qopkian@]p]^]oa@]p]?kjpatp. This points the data service to our LINQ to SQL queryable data context. At this point, check that the service implementation builds successfully.

9\. Delete the comments in the Ejepe]hevaOanre_a method and add the following two lines of code to the method to enable clients to query against all entities in the data service: _kjbec*OapAjpepuOap=__aooNqha$&(AjpepuOapNecdpo*=hh%7

_kjbec*OapOanre_aKlan]pekj=__aooNqha$&(Oanre_aKlan]pekjNecdpo*=hh%7

10\. Because we are using LINQ to SQL in our data access layer rather than LINQ to Entities, ADO.NET Data Services does not know what the keys of our entity sets are by default. To enable this, we must decorate the autogenerated P]^ha8P: classes, identifying the primary and foreign keys in the data context. To achieve this, first add a .NET component reference in the =lnaoo*@]p]*Oanre_ao*?qopkianOanre_a*@]p]*

Hejm project to the Ouopai*@]p]*Oanre_ao*?heajp assembly. Then add a new class to this project named ?qopkian@]p]^]oa@]p]?kjpatp*_o. This file will contain partial classes to the autogenerated P]^ha8P: classes produced from the LINQ to SQL designer.

11\. We are going to add some additional code into the newly created partial class, which will enable us to add data service key attributes to the LINQ to SQL–generated classes without amending the generated code. This approach also means we can regenerate the LINQ to SQL classes without losing our code. Change the code in the newly created ?qopkian@]p]^]oa@]p]?kjpatp*_o so it resembles the code in Listing 4-2.

C H A P T E R 4 N EXPOSING EXISTING WCF SOAP SERVICES AND .NET APIS THROUGH ADO.NET DATA SERVICES

**137**

**Listing 4-2.** *LINQ to SQL Partial Class Code to Wire Keys for ADO.NET Data Services* qoejcOuopai*@]p]*Oanre_ao*?kiikj7

j]iaol]_a=lnaoo*@]p]*Oanre_ao*?qopkianOanre_a*@]p]*Hejm

w

W@]p]Oanre_aGau$?qopkianÈ%Y

lq^he_l]npe]h_h]oo?qopkian

w

y

W@]p]Oanre_aGau$CajànÈ%Y

lq^he_l]npe]h_h]ooCajàn

w

y

W@]p]Oanre_aGau$O]hqp]pekjÈ%Y

lq^he_l]npe]h_h]ooO]hqp]pekj

w

y

y

12\. Open the sa^*_kjbec file in the service host. Note that adding the data service to the service host has automatically added an entry into the 8ouopai*Oanre_aIkàh+: configuration section that reads 8oanre_aDkopejcAjrenkjiajp]olJap?kil]pe^ehepuAj]^hà9pnqa+:. This configuration setting enables the WCF service host to use features from ASP.NET such as membership and roles. While we are not going to implement any features from ASP.NET in this exercise, we are going to leave this setting turned on; however, this means we have to make a minor change to the original SOAP service implementation to enable ASP.NET compatibility, because both the SOAP and REST endpoints are being hosted in the same process. To enable this, navigate to the ?qopkianI]j]caiajp class and add the following attribute to the top of the class definition:

W=olJap?kil]pe^ehepuNamqenaiajpo$NamqenaiajpoIkà9

=olJap?kil]pe^ehepuNamqenaiajpoIkà*=hhksà%Y

13\. Build the solution, make sure the service is running, and run the original test client, which calls the original SOAP service. This should produce the same results as it did in the previous exercise, proving that existing clients will not be broken by the SOAP service implementation change.

14\. Select the ?qopkian@]p]Oanre_a*or_ file from the service host web site, right- click, and choose View In Browser. If the new data service endpoint is running successfully, you should see the output from the browser as shown in Figure 4-9\. This displays the three entity sets surfaced by ADO.NET Data Services and LINQ to SQL.

![Image 27](index-144_1.jpg)

**138**

C H A P T E R 4 N EXPOSING EXISTING WCF SOAP SERVICES AND .NET APIS THROUGH ADO.NET DATA SERVICES

**Figure 4-9.** *The customer service REST endpoint viewed from the browser* 15\. Having built the data service, we now need to create a new test client to duplicate the results from the SOAP endpoint. Open a command prompt and execute the @]p]Or_Qpeh command from within the ?6X

SEJ@KSOXIe_nkokbp*JAPXBn]iaskngXr/*1 folder. Execute the command as @]p]Or_Qpeh*ata

+kqp6?qopkian@]p]Oanre_a*_o+qne: dppl6++hk_]hdkop6-034+=lnaoo*@]p]*Oanre_ao*

?qopkianOanre_a*Dkop+?qopkian@]p]Oanre_a*or_. This will generate a data service proxy for use in the test client console application.

16\. In Solution Explorer, right- click the ?heajp folder and select Add New Project. Select the console application template and name the project =lnaoo*@]p]*Oanre_ao*?qopkianOanre_a*@]p]?heajp. Take the

?qopkian@]p]Oanre_a*_s- generated file from the previous step and add the file into the newly created project by dragging the file from the folder it was created in and dropping it into the project. Add a .NET component reference to the Ouopai*@]p]*Oanre_ao*?heajp assembly.

17\. In the newly created test client, open the Lnkcn]i*_o file and change the code so that it reads the same as the code shown in Listing 4-3.

C H A P T E R 4 N EXPOSING EXISTING WCF SOAP SERVICES AND .NET APIS THROUGH ADO.NET DATA SERVICES

**139**

**Listing 4-3.** *The Code for the Data Service Test Client* qoejcOuopai7

qoejcOuopai*Hejm7

qoejcOuopai*@]p]*Oanre_ao*?heajp7

qoejc=lnaoo*@]p]*Oanre_ao*?qopkianOanre_a*@]p]*Hejm7

j]iaol]_a=lnaoo*@]p]*Oanre_ao*?qopkianOanre_a*@]p]?heajp

w

_h]ooLnkcn]i

w

op]pe_rkeÌ]ej$opnejcWY]nco%

w

ejpè9-7

opnejch]opj]ia9Oiepd7

++jkpa6pdaoanre_aQNEeolkejpejcpkhk_]hdkop6-034*

++Ebukqnsa^àrahkliajpoanranklajokj]èbbanajplknp

++ukqsehhjaàpk_d]jcapdeo*

?qopkian@]p]^]oa@]p]?kjpatp`]p]Oanre_a9

jas?qopkian@]p]^]oa@]p]?kjpatp$jasQne$dppl6++hk_]hdkop6-034+

=lnaoo*@]p]*Oanre_ao*?qopkianOanre_a*Dkop+

?qopkian@]p]Oanre_a*or_%%7

?kjokha*SnepaHeja$?]hhpkcap_qopkian^uè%7

++cappdabenop_qopkiansepdè-knjqhhebjkjanapqnjà*

?qopkian_qopkian9$bnki_ej`]p]Oanre_a*?qopkiano*

Atl]j`$O]hqp]pekj%*Atl]j`$Cajàn%

sdana_*?qopkianÈ99eòaha_p_%*BenopKn@ab]qhp$%7

?kjokha*SnepaHeja$

opnejc*Bkni]p$@ap]ehobkn_qopkianè6w,y(è%%7

**140**

C H A P T E R 4 N EXPOSING EXISTING WCF SOAP SERVICES AND .NET APIS THROUGH ADO.NET DATA SERVICES

eb$_qopkian9jqhh%

w

?kjokha*SnepaHeja$opnejc*Bkni]p$J]ia6w,yw-yw.y(

@]pakb>enpd6w/y(Cajàn6w0y(

_qopkian*O]hqp]pekj*O]hqp]pekj@ao_nelpekj(

_qopkian*BenopJ]ia(_qopkian*H]opJ]ia(

_qopkian*@]paKb>enpd(_qopkian*Cajàn*CajànJ]ia%%7

y

?kjokha*SnepaHeja$%7

?kjokha*SnepaHeja$?]hhpkcap_qopkiano^uh]opj]ia%7

++cap]hh_qopkianosdanapdah]opj]iaamq]hoOiepd

]j`napqnjpdanah]paò]hqp]pekj]j`cajànajpepuoapo

r]n_qopkiano9bnki_ej`]p]Oanre_a*?qopkiano*

Atl]j`$O]hqp]pekj%*Atl]j`$Cajàn%

sdana_*H]opJ]ia99h]opj]ia

oaha_p_7

bkna]_d$?qopkian_ej_qopkiano%

w

?kjokha*SnepaHeja$

opnejc*Bkni]p$@ap]ehobkn_qopkianè6w,y(_*?qopkianÈ%%7

?kjokha*SnepaHeja$

opnejc*Bkni]p$J]ia6w,yw-yw.y(@]pakb>enpd6w/y(Cajàn6

w0y(

_*O]hqp]pekj*O]hqp]pekj@ao_nelpekj(_*BenopJ]ia(_*H]opJ]ia(_*@]paKb>enpd(

_*Cajàn*CajànJ]ia%%7

y

y

y

y

18\. Set the new test client project as the startup project, build the solution, and run the console application.

The console application should run as shown in Figure 4-10, mirroring the read calls made by the SOAP test client.

![Image 28](index-147_1.jpg)

C H A P T E R 4 N EXPOSING EXISTING WCF SOAP SERVICES AND .NET APIS THROUGH ADO.NET DATA SERVICES

**141**

**Figure 4-10.** *The test client retrieving data from the new data service endpoint* **Implementing Write Operations in the Customer Data Service** Having created an ADO.NET data service endpoint that consumes the LINQ to SQL data access layer and surfaces read- only functionality, we now need to expose the write functionality for create, update, and delete operations. This requires the LINQ to SQL @]p]?kjpatp class to implement EQl`]p]^ha, which is used by ADO.NET Data Services to execute write operations.

To implement the EQl`]p]^ha interface on the LINQ to SQL data context (which is the EMqanu]^ha8P: implementation), the code needs to be placed inside a partial class for the generated data context so that regenerating the data context does not remove our code.

ADO.NET Data Services will look for an implementation of this interface, and the implementation requires you to reflect over the objects being updated and make the required calls to the data context. Table 4-1 describes the methods in the EQl`]p]^ha interface, which are implemented in Exercise 4- 4 using the LINQ to SQL data context.

**142**

C H A P T E R 4 N EXPOSING EXISTING WCF SOAP SERVICES AND .NET APIS THROUGH ADO.NET DATA SERVICES

**Table 4-1.** *IUpdatable Methods and Their Use*

**Method Name**

**Description**

=``Nabanaj_aPk?khha_pekj

Adds a resource to the given collection navigation property

?ha]n?d]jcao

Clears all changes made to entities in the underlying store

?na]paNaokqn_a

Called when a data service tries to add a resource by an HTTP POST

@ahapaNaokqn_a

Called when a data service tries to delete a resource by HTTP

DELETE

CapNaokqn_a

Get the resource as specified in the EMqanu]^ha8P: query (used for merge semantics)

NaoapNaokqn_a

Replaces the resource as specified in the EMqanu]^ha8P: query (used for replace semantics)

OapR]hqa

Sets the value of the specified property with the given value CapR]hqa

Gets the value of the specified property

O]ra?d]jcao

Saves all the changes in the underlying store

OapNabanaj_a

Sets the value of a navigation property

NaokhraNaokqn_a

Returns an instance of an object based on a resource

NaikraNabanaj_aBnki?khha_pekj

Removes a resource from a given collection navigation property We will need to make calls into the existing business logic layer to ensure that important business rules are shared between the SOAP and REST endpoints for these write operations.

This will be achieved in the ADO.NET Data Services implementation code by writing a change interceptor, which will call into the existing business logic layer.

N**Note** We would implement business logic for HTTP GET requests using a query interceptor in a similar way to how we will write our change interceptor.

The current customer application business logic layer encapsulates the business logic for specific business processes. In the customer service, the vast majority of business rules are contained when trying to persist (add or update) a customer entity. These business rules validate the customer entity being persisted. While in our example customer service these rules are fairly simple, they can be very complex in real- world scenarios. For example, persisting a customer might include a business process to authorize the new customer via a workflow.

In many business logic layers, business rules are tightly coupled to calls to the data access layer; in other words, a consumer of the customer business process would call into the Lanoeop method and execute both the business rules and (if successful) the call to the data access layer to add or update the customer record. In order for the ADO.NET Data Services implementation to make use of the business rules, they need to be accessible to the client without making the data access calls, as the ADO.NET Data Services implementation has the ability to call the data source built in. Implementing an update interceptor allows us to execute business rules prior to this data access work being carried out, and stop the data access call if necessary.

The final customer service architecture, exposing both SOAP and REST endpoints, is shown in Figure 4-11.

**Figure**

CHAPTER 4

ServiceHost<T>

DataServiceHost<T>

Service Contracts

Service Contracts

**4-11.**

ICustomerManagement

IRequestHandler

*The final customer service architecture*

N

ntracts

EXPOSING EXISTING WCF SOAP SERVICES

Service Implementation

Service Implementation

Customer

Data Co

CustomerManagement

CustomerDataService

Business Process Layer

CustomerProcess

estitinE

Data Access Layer

CustomerModel

AND .NET APIS THROUGH ADO.NET DATA SERVICES

CustomerData

Queryable Data Layer

CustomerDataContext

SQL

Database

**143**

**144**

C H A P T E R 4 N EXPOSING EXISTING WCF SOAP SERVICES AND .NET APIS THROUGH ADO.NET DATA SERVICES

**EXERCISE 4- 4: ADDING CREATE, UPDATE, AND DELETE FUNCTIONALITY TO THE DATA** **SERVICE**

In this exercise you will implement the EQl`]p]^ha interface on the LINQ to SQL @]p]?kjpatp so that write operations can be executed against the service. You will then write a change interceptor in the service implementation layer to reuse business logic from the service’s existing business logic layer. The finished code from this exercise can be downloaded from the Apress site (dppl6++sss*]lnaoo*_ki+^kkg+okqn_a_kà).

1\. With the solution created from Exercise 4- 3, add a .NET component reference to the Ouopai*@]p]*

Oanre_ao assembly to both the =lnaoo*@]p]*Oanre_ao*?qopkianOanre_a*@]p] and =lnaoo*

@]p]*Oanre_ao*?qopkianOanre_a*@]p]*Hejm projects, respectively. This reference is required in order to implement the EQl`]p]^ha interface on the data context.

2.

Open

the

?qopkian@]p]^]oa@]p]?kjpatp*_o file, which contains the LINQ to SQL partial classes that extend the classes generated by the LINQ to SQL designer. At the top of the file, add a qoejc declaration to Ouopai*@]p]*Oanre_ao. Add a partial class to this file for the ?qopkian@]p]^]oa@]p]?kjpatp class implementing the EQl`]p]^ha interface. This implementation of the interface uses reflection to reference the loosely typed objects passed in and executes methods in the LINQ to SQL data context to tie the interface to the implementation. This code is shown in Listing 4-4.

**Listing 4-4.** *Implementing the IUpdatable Interface for LINQ to SQL*

lq^he_l]npe]h_h]oo?qopkian@]p]^]oa@]p]?kjpatp6EQl`]p]^ha

w

nacekjEQl`]p]^haIai^ano

lq^he_rkè=``Nabanaj_aPk?khha_pekj$k^fa_pp]ncapNaokqn_a(

opnejclnklanpuJ]ia(k^fa_pnaokqn_aPk>a=`à`%

w

Pulap9p]ncapNaokqn_a*CapPula$%7

LnklanpuEjbk_khha_pekjLnklanpu9

CapLnklanpuEjbkBknPula$p(lnklanpuJ]ia(b]hoa%7

k^fa_p_khha_pekj9_khha_pekjLnklanpu*CapR]hqa$p]ncapNaokqn_a(

jqhh%7

_khha_pekj*CapPula$%*EjrkgaIai^an$=``(

>ejèjcBh]co*Lq^he_x>ejèjcBh]co*Ejop]j_ax

>ejèjcBh]co*EjrkgaIapdk`(

jqhh(_khha_pekj(jask^fa_pWYwnaokqn_aPk>a=`à`y%7

y

lq^he_rkè?ha]n?d]jcao$%

w

IapdkÈjbkie9pdeo*CapPula$%*CapIapdk`$?ha]n?]_da(

>ejèjcBh]co*Ejop]j_ax>ejèjcBh]co*JkjLq^he_x

>ejèjcBh]co*EjrkgaIapdk`%7

C H A P T E R 4 N EXPOSING EXISTING WCF SOAP SERVICES AND .NET APIS THROUGH ADO.NET DATA SERVICES

**145**

ie*Ejrkga$pdeo(jqhh%7

y

lq^he_k^fa_p?na]paNaokqn_a$opnejc_kjp]ejanJ]ia(opnejcbqhhPulaJ]ia%

w

Pulap9Pula*CapPula$bqhhPulaJ]ia%7

EP]^hap]^ha9CapP]^haBknPula$p%7

k^fa_pr]hqa9?kjopnq_p$p%7

p]^ha*EjoanpKjOq^iep$r]hqa%7

napqnj$r]hqa%7

y

lq^he_rkè@ahapaNaokqn_a$k^fa_pp]ncapNaokqn_a%

w

EP]^hap]^ha9pdeo*CapP]^ha$p]ncapNaokqn_a*CapPula$%%7

eb$p]^ha99jqhh%

w

pdnksjas

@]p]Oanre_aAt_alpekj$B]ehàpkhk_]pap]^habknnaokqn_a%7

y

p]^ha*@ahapaKjOq^iep$p]ncapNaokqn_a%7

y

lq^he_k^fa_pCapNaokqn_a$EMqanu]^hamqanu(opnejcbqhhPulaJ]ia%

w

k^fa_pnaoqhp9jqhh7

bkna]_d$k^fa_pepaiejmqanu%

w

eb$naoqhp9jqhh%

w

pdnksjas

@]p]Oanre_aAt_alpekj$=oejchanaokqn_aeoatla_pà%7

y

naoqhp9epai7

y

eb$naoqhp99jqhh%

w

pdnksjas@]p]Oanre_aAt_alpekj$0,0(Naokqn_ajkpbkqj`%7

y

eb$bqhhPulaJ]ia9jqhh%

**146**

C H A P T E R 4 N EXPOSING EXISTING WCF SOAP SERVICES AND .NET APIS THROUGH ADO.NET DATA SERVICES

w

eb$naoqhp*CapPula$%*BqhhJ]ia9bqhhPulaJ]ia%

w

pdnksjas@]p]Oanre_aAt_alpekj$Naokqn_apulaieoi]p_d%7

y

y

napqnj$naoqhp%7

y

lq^he_k^fa_pCapR]hqa$k^fa_pp]ncapNaokqn_a(opnejclnklanpuJ]ia%

w

Pulap9p]ncapNaokqn_a*CapPula$%7

LnklanpuEjbkle9CapLnklanpuEjbkBknPula$p(lnklanpuJ]ia(b]hoa%7

k^fa_pr]hqa9jqhh7

pnu

w

r]hqa9le*CapR]hqa$p]ncapNaokqn_a(jqhh%7

y

_]p_d$At_alpekjat%

w

pdnksjas@]p]Oanre_aAt_alpekj$opnejc*Bkni]p$

B]ehàcappejclnklanpuw,yr]hqa(lnklanpuJ]ia%(at%7

y

napqnj$r]hqa%7

y

lq^he_rkèNaikraNabanaj_aBnki?khha_pekj$k^fa_pp]ncapNaokqn_a(

opnejclnklanpuJ]ia(k^fa_pnaokqn_aPk>aNaikrà%

w

Pulap9p]ncapNaokqn_a*CapPula$%7

LnklanpuEjbk_khha_pekjLnklanpu9

CapLnklanpuEjbkBknPula$p(lnklanpuJ]ia(b]hoa%7

k^fa_p_khha_pekj9_khha_pekjLnklanpu*CapR]hqa$p]ncapNaokqn_a(

jqhh%7

_khha_pekj*CapPula$%*EjrkgaIai^an$Naikra(

>ejèjcBh]co*Lq^he_x>ejèjcBh]co*Ejop]j_ax

>ejèjcBh]co*EjrkgaIapdk`(

jqhh(_khha_pekj(jask^fa_pWYwnaokqn_aPk>aNaikrày%7

y

lq^he_k^fa_pNaoapNaokqn_a$k^fa_pnaokqn_a%

C H A P T E R 4 N EXPOSING EXISTING WCF SOAP SERVICES AND .NET APIS THROUGH ADO.NET DATA SERVICES

**147**

w

++Kjhunamqenàbknnalh]_aoai]jpe_o

pdnksjasJkpEilhaiajpaÀt_alpekj$%7

y

lq^he_k^fa_pNaokhraNaokqn_a$k^fa_pnaokqn_a%

w

napqnj$naokqn_a%7

y

lq^he_rkeÒ]ra?d]jcao$%

w

^]oa*Oq^iep?d]jcao$%7

y

lq^he_rkeÒapNabanaj_a$k^fa_pp]ncapNaokqn_a(

opnejclnklanpuJ]ia(k^fa_plnklanpuR]hqa%

w

pdeo*OapR]hqa$p]ncapNaokqn_a(lnklanpuJ]ia(lnklanpuR]hqa%7

y

lq^he_rkeÒapR]hqa$k^fa_pp]ncapNaokqn_a(

opnejclnklanpuJ]ia(k^fa_plnklanpuR]hqa%

w

Pulap9p]ncapNaokqn_a*CapPula$%7

LnklanpuEjbkle9CapLnklanpuEjbkBknPula$p(lnklanpuJ]ia(pnqa%7

pnu

w

le*OapR]hqa$p]ncapNaokqn_a(lnklanpuR]hqa(jqhh%7

y

_]p_d$At_alpekjat%

w

pdnksjas@]p]Oanre_aAt_alpekj$

opnejc*Bkni]p$Annknoappejclnklanpuw,ypkw-y(

lnklanpuJ]ia(lnklanpuR]hqa%(

at%7

y

y

lner]paLnklanpuEjbkCapLnklanpuEjbkBknPula$Pulap(

opnejclnklanpuJ]ia(^kkhoappan%

w

LnklanpuEjbkle9jqhh7

pnu

**148**

C H A P T E R 4 N EXPOSING EXISTING WCF SOAP SERVICES AND .NET APIS THROUGH ADO.NET DATA SERVICES

w

>ejèjcBh]cobh]co9>ejèjcBh]co*Lq^he_x

>ejèjcBh]co*Ejop]j_a7

bh]cox9oappan;>ejèjcBh]co*OapLnklanpu6

>ejèjcBh]co*CapLnklanpu7

le9p*CapLnklanpu$lnklanpuJ]ia(bh]co%7

eb$le99jqhh%

w

pdnksjas@]p]Oanre_aAt_alpekj$

opnejc*Bkni]p$B]ehàpkbej`lnklanpuw,ykjpulaw-y(

lnklanpuJ]ia(p*J]ia%%7

y

y

_]p_d$At_alpekjat_alpekj%

w

pdnksjas@]p]Oanre_aAt_alpekj$

opnejc*Bkni]p$Annknbejèjclnklanpuw,y(lnklanpuJ]ia%(

at_alpekj%7

y

napqnj$le%7

y

lner]paEP]^haCapP]^haBknPula$Pulap%

w

EP]^hap]^ha9pdeo*CapP]^ha$p%7

eb$p]^ha99jqhh%

w

pdnksjas@]p]Oanre_aAt_alpekj$

opnejc*Bkni]p$Jkp]^habkqj`bknpulaw,y(p*J]ia%%7

y

napqnj$p]^ha%7

y

lner]paop]pe_k^fa_p?kjopnq_p$Pulap%

w

?kjopnq_pknEjbk_e9p*Cap?kjopnq_pkn$Pula*AilpuPulao%7

eb$_e99jqhh%

w

pdnksjas@]p]Oanre_aAt_alpekj$

opnejc*Bkni]p$Jkàb]qhp_pknbkqj`bknpulaw,y(p*J]ia%%7

y

napqnj$_e*Ejrkga$jqhh%%7

y

aj`nacekj

C H A P T E R 4 N EXPOSING EXISTING WCF SOAP SERVICES AND .NET APIS THROUGH ADO.NET DATA SERVICES

**149**

y

3.

Open

the

?qopkian@]p]Oanre_a*_o file in the service implementation project. Add the following two qoejc declarations to the top of file, required to call into the customer application business logic layer: qoejc=lnaoo*@]p]*Oanre_ao*?qopkianOanre_a*>qoejaooHkce_7

qoejc=lnaoo*@]p]*Oanre_ao*?qopkianOanre_a*>qoejaooAjpepeao7

4\. Add a change interceptor method to the ?qopkian@]p]Oanre_a class that intercepts calls to change a ?qopkian entity. The method will consume the ?qopkianLnk_aoo (business layer) class and call the EoLanoeopR]hè method to validate that a change can be made to the customer entity. In order to call this method, you need to create a ?qopkianIkàh entity class, which is an entity that the business layer uses to represent a customer. This entity can be created by assigning property values from the ?qopkian entity exposed by LINQ to SQL. The code for this class is shown in Listing 4-5.

**Listing 4-5.** *The Change Interceptor, Consuming the Customer Business Logic Layer* W?d]jcaEjpan_alpkn$?qopkiano%Y

lq^he_rkèKj?qopkiano?d]jca$?qopkian_(Ql`]paKlan]pekjoklan]pekjo%

w

?qopkianIkàh_qopkian9jas?qopkianIkàh

w

È9_*?qopkianÈ(

BenopJ]ia9_*BenopJ]ia(

H]opJ]ia9_*H]opJ]ia(

@]paKb>enpd9_*@]paKb>enpd(

Cajàn9jasCajànIkàh

w

È9_*CajànÈ

y(

O]hqp]pekj9jasO]hqp]pekjIkàh

w

È9_*O]hqp]pekjÈ

y

y7

?qopkianLnk_aoolnk_aoo9jas?qopkianLnk_aoo$%7

eb$lnk_aoo*EoLanoeopR]hè$_qopkian%%

w

opnejciaoo]ca9?qopkianajpepueojkpr]hè*

?d]jcaklan]pekjb]ehà7

pdnksjas@]p]Oanre_aAt_alpekj$0,,(iaoo]ca%7

**150**

C H A P T E R 4 N EXPOSING EXISTING WCF SOAP SERVICES AND .NET APIS THROUGH ADO.NET DATA SERVICES

y

y

5\. Open the data service test client Lnkcn]i*_o file. In this class, add the code shown in Listing 4-6 to the bottom of the I]ej method to test adding a new customer to the service.

**Listing 4-6.** *Adding Customer Calls to the Test Client* op]pe_rkeÌ]ej$opnejcWY]nco%

w

++]``pdabkhhksejc_kàpkpda^kppki

kbpdaateopejcI]ejiapdk`****

?qopkianjas?qopkian9jas?qopkian

w

BenopJ]ia9Feiiu(

H]opJ]ia9>nksj(

@]paKb>enpd9jas@]paPeia$-511(-,(/,%(

CajànÈ9I(

O]hqp]pekjÈ9-

y7

`]p]Oanre_a*=``Pk?qopkiano$jas?qopkian%7

@]p]Oanre_aNaolkjoanaolkjoa9`]p]Oanre_a*O]ra?d]jcao$%7

eb$naolkjoa*D]oAnnkno%

w

?kjokha*SnepaHeja$

opnejc*Bkni]p$Jas_qopkiansepdèw,y_na]pà(

jas?qopkian*?qopkianÈ%%7

y

y

6\. Build the solution and run the test harness to validate that the customer is being created successfully, as shown in Figure 4-12.

![Image 29](index-157_1.jpg)

C H A P T E R 4 N EXPOSING EXISTING WCF SOAP SERVICES AND .NET APIS THROUGH ADO.NET DATA SERVICES

**151**

**Figure 4-12.** *The data services client inserting a new customer entity* **Summary**

In this chapter, we have taken a typical (albeit simplified) legacy SOAP service implemented using WCF, refactored it to prepare it for adding an additional ADO.NET data service RESTful endpoint, reusing as much of the existing code base as possible.

It is unlikely that your existing applications and services exactly match the logical architecture described here. But the scenario described here is common to many existing solutions, and hopefully this chapter has helped you to start thinking about how and what you can reuse from your existing investment.

The key message of this chapter is that you should not consider ADO.NET Data Services to only be something of interest for green field projects; there are plenty of architectural strategies you can use to evolve your current applications to services to support REST endpoints while keeping your current investment live and maintainable.

P A R T 3

ADO.NET Data Services

from the Outside

**One of the great promises of service- oriented architecture is software reuse. Developers** **invest a significant amount of time designing a service in support of this goal. Software** **designed for reuse has a higher cost of development; therefore the worst outcome for such** **a development is to not reuse it, because there is no return on the additional investment.**

**When developers design services, they normally take time to consider the design of a service from the inside. The design of a service from the inside is important for performance,** **scalability, and maintainability. We employ techniques such as separating logic into discrete layers, using design patterns, and performing unit tests to ensure maintainability.**

**We will pay attention to our database designs and object models to gain the optimum performance for our needs, and we’ll endeavor to ensure that the architecture can scale out** **across a server farm without single points of failure that will impact resilience.**

**Yet for all the considerations of designing a service from the inside, many developers pay** **little attention to the design of a service from the outside, or in other words, how to design** **a service from the perspective of the consumer.**

**The impact of not designing a service that can be easily consumed is that it will put** **developers off of using your service. If your service is a public- facing service, this may** **discourage customers from your business. If your service is internal to your enterprise,** **it may encourage others to develop their own services that duplicate the functionality of** **your service. Thus, not giving due consideration to how your service can be consumed will** **impact its adoption, and therefore reduce the reuse of your service.**

**The best way to design a service from the outside is to consider how your service will be** **consumed in code. In the case of ADO.NET Data Services, this means considering whether** **the entity sets you surface have an elegant structure that is simple to understand and easy** **to work with. “Easy to work with” can mean having a logical URI structure, or it can mean** **it is easy to present in a user interface with a minimum of effort.**

**The other important aspect of designing services from the outside is to consider what mix** **of technologies your clients are likely to target. Increasingly, this is likely to be a broad** **set of technologies from web sites delivering rich user experiences through a technology** **like Silverlight to a business process needing to consume a service in middleware such as** **BizTalk Server.**

**Through the next four chapters of this book, we will explore the consumption of data services in several common scenarios: ASP.NET AJAX web sites, mashup sites, Silverlight** **applications, and BizTalk Server. These are some of the most common technologies that** **you are likely to consider when developing a data service for use in your enterprise.**

C H A P T E R 5

ASP.NET and AJAX Solutions

**T**he majority of end users associate using the Internet with opening a browser to access web sites. While accessing web sites, users are connecting to web servers via HTTP using request-reply messaging to pull web pages down from different addresses (URLs). This statement has been true since the beginning of the Internet, but what continues to evolve is the format and type of content being returned in the response messages received by users.

The most common content type returned in response messages is Hypertext Markup Language (HTML), which is interpreted by browsers to present information with visual layout and styling. HTML is an example of a markup language. All markup languages share the separation of information and associated metadata. The metadata used in HTML describes how the information should be displayed to the user in the browser. The browser interprets the HTML

metadata and presents the information back to the user in a browser window.

Typical content from web pages does not just contain HTML. The content can include richer content from plug- ins such as Flash or Silverlight. In addition to this, most web sites exploit the browser’s capability to interpret JavaScript and Cascading Style Sheets (CSS). CSS

is used to separate the HTML page’s style and layout from the HTML itself. This level of separation provides cleaner markup and promotes reuse of styles across web pages within a site, making a site more maintainable. Additionally, CSS can be used to “skin” a site, providing different styles that can be personalized to a user’s preferences. JavaScript is a procedural language, interpreted and executed by browsers to enrich web pages. Using JavaScript, it is possible to interact with the HTML content, CSS, and the browser itself. HTML content can be manipulated using the HTML Document Object Model (DOM), which gives you programmatic access to the HTML via JavaScript.

HTML is not the only markup language used in web development. Other markup languages are used for different purposes; indeed the Atom format used by ADO.NET Data Services is one such example, providing a specific implementation of XML to describe the data returned from an ADO.NET Data Services request. ASP.NET also has its own markup language, which describes how a web server will generate appropriate HTML content for return in a response message. This will be discussed in the section “The ASP.NET Server- Side Model” later in this chapter.

**The Evolution of Web Applications**

The richness of content provided by web sites on the Internet has evolved dramatically over the past ten years. The driving force behind this evolution has been competition between web sites for users, underpinned by competition and innovation between browsers. As innovations have become adopted by web sites, end- user expectations have in turn been raised, causing **155**

**156**

C H A P T E R 5 N A S P . N E T A N D A J A X S O L U T I O N S

other web sites to follow suit in improving and updating their user experiences. Thus, HTML, CSS, and JavaScript “standards” have progressed and changed while the Internet matures. All Internet standards are prone to interpretation by browser vendors. A cynic will tell you that the differences in the way Firefox and Internet Explorer render content are down to great vendor conspiracy theories. But the reality is more likely to be a different interpretation of an unclear set of specifications for standards. What is clear though is that the evolution of browsers’ use of standards has converged with every new version, while still enabling new features for developers to exploit.

What is the difference between the terms “web site” and “web application”? Loosely speaking, they are the same thing, but the term “web application” is more commonly used when referring to web pages that drive an application with a specific purpose. For example, an online banking site would be a web application that enables you to manage your finances, whereas the bank’s corporate web site is more general information about the bank, with no specific application to use. Web applications normally contain much more business logic and are more data driven than web sites. Most data stored by web applications needs to be centrally stored on a database so that it can be shared between users. For example, product inventory on an e- commerce web site needs to be shared by all shoppers so that they know what the web site sells and how much stock the site has of a given product.

Centrally located databases for web applications introduce the need for running logic on the server; we must take data stored in our central database and present it to the user’s browser in HTML. The logic we need to execute will contain some data access code to execute SQL against the database, but we may also need to execute complex business rules or workflow as part of a business process before ultimately rendering a page of HTML. ASP.NET

forms the foundations for executing logic on a web server and rendering the content back to the browser in HTML.

Because of the need to locate data in one place on a secure server, executing server- side logic will always by necessary. The cost of executing server- side logic is the cost of a browser-to- server round- trip, which is a key consideration for web developers; the more logic that can run on the browser, the fewer server round- trips will be required. In the early days of web applications, almost all business logic would be run on the web server. Browser standards had not converged as much as they have today, and getting JavaScript code to execute business logic correctly across the most commonly used browsers was extremely difficult.

Another important reason why older web applications were very server centric is because the only HTTP requests sent from older browsers were for web pages containing HTML for presentation; so if you wanted to get a list of products from a database, execute some business logic, and return some HTML to a browser, you would have to execute this within a single HTTP request-and- response round- trip of a web page. This limitation meant that there was little opportunity for rich user experiences because any interaction with data on the web server would force a refresh on the entire web page.

Microsoft released a technology in Internet Explorer 5.0 called XMLHTTP. It was an ActiveX

control that enabled an already downloaded web page to make an HTTP request from within JavaScript and then use the response content to manipulate the HTML DOM. Microsoft originally developed this technology to support a richer user experience in its Outlook web client, where HTTP requests were made to a web server fronting Exchange, and XML would be returned in response messages, which were used by JavaScript to manipulate the HTML DOM. Other browsers such as Firefox began to include support for XMLHTTP by around 2002\. Common

C H A P T E R 5 N A S P . N E T A N D A J A X S O L U T I O N S

**157**

support across modern browsers opened up the widespread adoption of techniques using XMLHTTP commonly known as AJAX, or Asynchronous JavaScript and XML.

AJAX relies on the ability to use XMLHTTP to make background HTTP requests while a web page is already rendered in a browser. Calls to an XMLHTTP object are made from within JavaScript, usually retrieving data for display on a page of HTML. The key difference between a web page using AJAX and a traditional web page is that the initial web page of HTML will be requested from the web server, and then that page will in turn request the **data** to display in the web page. The XMLHTTP response is therefore not normally in HTML format, but is instead data manipulated client side by JavaScript. As the name implies, XMLHTTP was originally used to retrieve responses in XML format, but currently most AJAX web pages rely on responses in JSON format rather than XML. This is because by using JSON the JavaScript language does not have to deserialize the response data; the JSON format is native JavaScript, making it more efficient for the browser to handle.

AJAX requests for data are normally made against one or more services that execute server-side logic to work with data stored in databases. ADO.NET Data Services provides the ideal foundation for developing such services, because these services include the ability to serialize the response message into either Atom or JSON, meaning that they are easy to consume within an AJAX page using JavaScript. ASP.NET 3.5 now includes rich AJAX support, making it easier to develop AJAX web applications that consume services that support JSON such as those developed using ADO.NET Data Services.

ASP.NET 3.5 includes a O_nelpI]j]can control, which provides cross- browser plumbing to make XMLHTTP requests. It also provides a rich client- side framework, known as the Microsoft AJAX Library, for use within JavaScript. This library provides cross- browser APIs to manipulate the HTML DOM, as well as some language constructs such as inheritance and namespacing that supply structure and promote reuse within JavaScript.

Alongside the AJAX capabilities that ASP.NET 3.5 brings, Visual Studio 2008 provides the ideal development environment for developing web applications. It introduced support for JavaScript IntelliSense and enriched its support for JavaScript debugging, making development using JavaScript as easy as working with server- side code in C#. The environment also includes a much improved WYSIWYG designer for HTML and ASP.NET markup, which provides deep support for managing CSS files.

The existence of ADO.NET Data Services owes as much to the advance of web development techniques as it does to the evolution of services using REST. The remainder of this chapter will be devoted to describing ASP.NET in more detail, and how you can consume ADO.NET Data Services either server side using C# code or client side using AJAX techniques.

**The ASP.NET Server- Side Model**

Through each new version of the .NET Framework, ASP.NET has expanded upon its server- side capabilities to become an extremely powerful technology to develop web applications with.

An ASP.NET web page (commonly known as an ASPX file) is the same as any other web page except that it has some content that will execute logic on the web server (referred to as server side). Such content is made up of ASP.NET markup and C# code. The ASP.NET markup is contained within other HTML markup and normally separated from the C# code, which is contained in a separate file (commonly referred to as a code- behind or code- beside file).

ASP.NET markup is made up of ASP.NET controls that are interpreted by a web server to render HTML that the ASP.NET controls represent. Because the controls are rendered into HTML

**158**

C H A P T E R 5 N A S P . N E T A N D A J A X S O L U T I O N S

server side, it is possible to use information known to the web server to influence what HTML is rendered. For example, data from a database can be bound to an ASP.NET CnèReas control in markup to render repeating HTML for each item in a database.

The C# code that accompanies ASP.NET web page markup is contained within a class that represents the page being executed. This class inherits from the ASP.NET L]ca class, which provides a place for custom logic to be executed as part of the execution of the page itself. The L]ca class exposes events that can be handled at different points during the page’s life cycle.

The code written in these event handlers have complete access to the web page’s control tree.

The **control tree** is an object model built to access the controls contained in the page markup.

This interaction between page markup and code- behind makes the model exposed by ASP.

NET extremely powerful. The number of prebuilt controls provided by ASP.NET makes the building of the data- driven web applications much more productive than if you were to generate the required HTML by hand.

**THE PITFALLS OF ASP.NET CONTROLS**

For all the benefits of the ASP.NET model of using rich controls in markup that render HTML, one common complaint often cited is the lack of control this brings over the output HTML that the built- in controls render.

As HTML standards have changed, some of the HTML emitted by controls such as the CnèReas is not very standards compliant. To resolve this issue, you can apply the CSS Control Adapters, which are freely downloadable from dppl6++sss*]ol*jap+_oo]`]lpano+. The CSS Control Adapters change how many of the most commonly used ASP.NET controls render the output HTML. This technique can be used for any other controls not covered by the adapters.

**Commonly Used ASP.NET Controls**

An ASP.NET web page mixes client- side HTML with server- side ASP.NET markup consist-ing of ASP.NET controls. Table 5-1 lists some example ASP.NET controls and describes their purpose.

**Table 5-1.** *Example ASP.NET Controls*

**Control**

**Purpose**

8]ol6>qppkj+:

Renders an HTML input button with events to run sever- side code when the button is clicked.

8]ol6H]^ah+:

Renders text inside a 8ol]j+: HTML element.

8]ol6CnèReas+:

Renders a table- based view of multiple columns of data, with paging and sorting built in.

8]ol6HeopReas+:

Renders data into any templated HTML. This control is a flexible repeater control.

8]ol6Hkcej+:

Enables a user to log in and then authenticate using a membership provider.

8]ol6PnaaReas+:

Renders a tree view based on hierarchical data.

8]ol6Iajq+:

Renders a menu. This control can be used with a site map to manage navigation across the site.

C H A P T E R 5 N A S P . N E T A N D A J A X S O L U T I O N S

**159**

**Forms and Postbacks**

ASP.NET web pages work using a page architecture that posts back HTML form data. A page is initially retrieved by a browser using an HTTP GET request (executing the web page once on the web server). Once the HTML page is returned to the browser, the user may submit the contents of the form (for example, by clicking an input button), which causes an HTTP POST

request to the same page. This is commonly referred to as a **postback**. Data entered on the form is available server side. For example, a user may input user credentials and submit this data via a form, which can then be examined server side. If you need to interact with an ASP.

NET control in the code- behind, you must place the ASP.NET control within the form. Checking whether a page is currently in a postback cycle can be easily examined by checking the value of the EoLkop>]_g property of the L]ca object.

**State Management**

The HTTP protocol is a stateless protocol. This means that once a response is returned for a web page, none of the information submitted (state) is kept in memory on the web server.

This is contrary to thicker client Windows applications, where you normally store application state in memory (on the client). The fact that HTTP is a stateless protocol helps web servers scale to large numbers of requests, because memory is not used up by unnecessary state. It does mean, however, that web developers have to apply strategies for managing state in web applications, because a truly stateless application would be useless.

ASP.NET provides several mechanisms for maintaining state from page request to page request. Table 5-2 lists the most commonly used methods for maintaining state.

**Table 5-2.** *ASP.NET Common Mechanisms for Maintaining State* **State Method**

**Description**

ReasOp]pa

Serializes object state for a page into a hidden input element on the request form.

MqanuOpnejc

Places text- based state into a page URL’s query string.

Oaooekj

Stores object state into a Oaooekj collection on the web server that is either stored in memory or persisted to a database. Session state is stored per user session.

Lnkbeha

Stores object state into a Lnkbeha object persisted to a store configured by the LnkbehaLnkreàn. Profile state is stored per user and persists beyond the user ending the session.

?]_da

Stores objects based on a cache key in memory on the web server. The contents of the cache is accessible to all users, but is not maintained across web servers in a farm.

?kkgea

Stores state on the user’s browser, as long as the user has cookies enabled.

Each method of storing state has strengths and weaknesses and should be applied for different purposes. You should consider which methods of storing state to use before diving into writing code for a web page, based on how the page is used and by whom; for example, a page may be read- only or it may post back a lot of form information to the web server. You should not assume the same method for managing state best suits all the pages in your web application. It should also be recognized that all the state methods provided by ASP.NET are very generic, so you may opt to maintain all the data in a database instead. Following are examples of when to use these state methods:

**160**

C H A P T E R 5 N A S P . N E T A N D A J A X S O L U T I O N S

s 5SE?]_da when lots of different users would make exactly the same call to a database; the cost of the call is expensive, and the data in the database rarely changes.

s 5SELnkbeha when you are storing user preferences state that you want to persist between browser sessions.

s 5SE?kkgeao to store state that is not business critical if it is lost. A good example of this is remembering a logged- in user returning to web site, meaning that user does not need to log in again.

s 5SEMqanuOpnejc when the data is something you want to be able to navigate to via a URL.

s 5SEReasOp]pa on a data input form where there are postbacks to a server and you need to maintain the data that was entered before the page was submitted.

s 5SEOaooekj to stored browser session state that will be lost once the browser is closed.

Use Oaooekj when nothing else better fits.

**IS VIEWSTATE THE WORK OF THE DEVIL?**

Of all the state management tools in the ASP.NET box, ReasOp]pa is without a doubt the most abused, probably because it hides a multitude of web developer sins. The reason it is abused is because it is so easy to use and so helpful; just take an object from your code- behind, throw it into ReasOp]pa, and when you next post back the page, it is still there!

Nothing in life is free, and many web developers fail to look at the cost of ReasOp]pa, which is page bloat. The size of the data stored in the hidden input element created by ReasOp]pa grows as each object is saved in ReasOp]pa, which can add tens of kilobytes onto the page size.

Use of ReasOp]pa with ADO.NET Data Services clients is limited anyhow, because the generated types are not marked as Oane]hev]^ha, meaning that you cannot stored them in ReasOp]pa or Oaooekj.

ReasOp]pa is not evil; it is very useful. However, like all power, you must learn to use it carefully and considerately.

**The Page Life Cycle**

When an ASP.NET page is executed on a web server, the L]ca object runs through a page life cycle, where code is executed server side. Custom code that we write in a web page’s code- behind is executed using event handlers during the page life cycle. Table 5-3 lists the main events that occur during a page life cycle (in order), and what you can use the events for.

C H A P T E R 5 N A S P . N E T A N D A J A X S O L U T I O N S

**161**

**Table 5-3.** *ASP.NET Page Events Fired During the Page Life Cycle* **Event**

**Purpose**

LnaEjep

Fires before the control tree is created. Used to change themes or master pages dynamically.

Ejep

Fires after the control tree is instantiated. At this point the controls are created but not fully set up.

Ejep?kilhapa

Fires after the control tree has been completely created.

LnaHk]`

Fires before the load event and is the last point at which the page is accessed before loading ReasOp]pa.

Hk]`

Fires after ReasOp]pa is loaded. Used to set properties on controls and bind data.

Hk]`?kilhapa

Fires after all control events have fired (control events are not listed here).

LnaNajàn

Fires before control HTML is rendered. Can be used to make final changes to controls before they are rendered.

Qjhk]`

Fires after all controls have been rendered. Can be used to perform any cleanup code.

Table 5-3 does not list events fired by each control in the control tree. Control events fire between Hk]ànd Hk]`?kilhapa.

**Data Binding**

**Data binding** is the ability to take data returned from a database, API, or service (such as a data service) and render the data into some UI markup without the need to write lengthy code. Data binding support in ASP.NET controls comes in two parts: controls that expose properties that you can bind data to and controls that support collections of data to repeat markup for each item in any collection that implements EAjqian]^ha.

Data binding against properties on an ASP.NET control is handled in markup using a binding expression. A binding expression syntax is 8! *Atlnaooekj*!:, where the contents of this complete expression are replaced by the data contained in the expression.

All ASP.NET controls that can be bound to a collection of data inherit from @]p]>kqj`?kjpnkh.

Such example controls include the CnèReas control, the HeopReas control, and the @]p]Heop control. Controls that inherit from the @]p]>kqj`?kjpnkh provide two different ways of binding a collection of data to the control: either programmatically or using ASP.NET markup.

To implement data binding using ASP.NET markup, the @]p]>kqj`?kjpnkh exposes a property named @]p]Okqn_aE@, which should be set in markup to point to a control that inherits from @]p]Okqn_a?kjpnkh. Data source controls are nonvisual controls used to retrieve data from the underlying data source in ASP.NET markup. Example data source controls include the K^fa_p@]p]Okqn_a and the Omh@]p]Okqn_a.

The second method of implementing data binding using a @]p]>kqj`?kjpnkh is to execute data binding programmatically. To achieve this, the @]p]>kqj`?kjpnkh exposes a @]p]Okqn_a property and a @]p]>ej` method. The @]p]Okqn_a property is set to be the data returned from an API or service, and the @]p]>ej` method binds the data to the control.

**162**

C H A P T E R 5 N A S P . N E T A N D A J A X S O L U T I O N S

**WHICH DATA BINDING METHOD IS BEST?**

The data source control model for data binding was introduced in ASP.NET 2.0, and when it first appeared, many thought that it superseded the older method of implementing data binding. However, many web developers hit the limitations of the data source control approach, and criticized the new model. The reality is that both models have strengths and weaknesses.

Using the data source control model gives clear separation of concerns between the view (the data bound control) and the data source. It also provides a reduced amount of code in the code- behind, and in simple scenarios, it can mean zero code. Additionally, developers get helpful design- time support for data source controls, making it easy to access data via a data source control.

While using data source controls provides some benefits over programmatically handling data binding, it does limit your control over the data binding mechanics. Typically, data source controls always rebind data regardless of whether the page is being retrieved for the first time or posted back. By applying data binding in code, you gain more control over when and how often your controls rebind data. This is particularly important on pages that post back to the server a lot, such as pages that require a lot of input fields.

Data bound controls also provide the ability to template the markup produced for each item in collection. Templating is a key concept of data bound controls, because it enables a developer to control exactly what contents to render for each item being displayed by a control. Controls such as the CnèReas provide the ability to create templates not only for read- only data, but also for editing data.

**Partial Postbacks with the Update Panel**

Every web form postback requires a server round- trip. Traditionally, this means refreshing the entire page when the response is received. The Ql`]paL]jah control solves the problem of postback page flicker by executing an AJAX- style XMLHTTP request on the browser, submitting the form contents in what is known as a **partial postback**. ASP.NET is able to understand that the postback is partial by examining a special HTTP header on the form post. Server side, the ASP.NET page executes a full- page life cycle as normal, but the page only renders the HTML fragment needed by the partial postback. Once the response is received client side by XMLHTTP, the HTML DOM is manipulated automatically, swapping out the HTML fragment.

The Ql`]paL]jah control requires the creation of the O_nelpI]j]can control, discussed in more detail in the section “The ASP.NET AJAX Client- Side Model” later in this chapter.

**HANDLE THE UPDATE PANEL WITH CARE**

Update panels provide a quick-and- easy way to “AJAXify” server- side pages, but their cost should be properly understood before applying them. This cost is the need to execute a full server- side page life cycle on every page postback within the update panel.

The true problem of update panels is that they can hide a multitude of sins; it is all too easy to quick fix a usability issue caused by excessive post backs by simply wrapping an update panel around the offend-ing markup. Indeed, it is not uncommon for lazy developers to just wrap an entire page in an update panel.

But really, this is not solving the problem at all; it is merely hiding it.

C H A P T E R 5 N A S P . N E T A N D A J A X S O L U T I O N S

**163**

The best way to treat update panels is to apply them to a server- side page after the fact. Forget about them right until you have developed a server- side page that you would be happy with releasing without update panels. Applying them at this point makes them a welcome free lunch. Also, be sure to apply update panels to the smallest possible region of markup on the page, because this greatly affects how big the size of the HTTP request is in partial postback scenarios.

**Putting It All Together**

Figure 5-1 shows a diagram that illustrates how an ASP.NET web page executes with a page life cycle using postbacks, and binding data.

**End-User PC**

**Web Server**

**Browser**

**Web Site**

User enters URI

Page Life Cycle

HTTP GET Request

1.

Page.aspx

Page.aspx

.dll

HTTP Response

User clicks button

Page Life Cycle

HTTP POST Request (With or Without UpdatePanel)

2.

Page.aspx

Page.aspx

.dll

HTTP Response

**Figure 5-1.** *ASP.NET server- side model executing code on the web server in the page life cycle* **Using ADO.NET Data Services with ASP.NET Server Side**

In order for an ASP.NET web page to call a data service server side, ADO.NET Data Services proxy code needs to be executed from the code- behind in C#. Using the ASP.NET server- side model, the code- behind acts as a client to the data service. When the proxy calls the service from the web server, it will create an HTTP request message to the data service using the relevant URI. This model is shown in Figure 5-2.

![Image 30](index-169_1.jpg)

**164**

C H A P T E R 5 N A S P . N E T A N D A J A X S O L U T I O N S

**End-User PC**

**Web Server**

**Browser**

**Web Site**

**Service Host**

User enters URI

HTTP GET Request

1.

Page.aspx

Page.aspx

.dll

HTTP Response

User clicks button

HTTP POST Request

HTTP GET Request

2.

Page.aspx

Page.aspx

.dll

HTTP Response

ATOM Response

Service.svc

**Figure 5-2.** *Calling a data service from the ASP.NET server side* It is possible to use the Sa^?heajp and Sa^Namqaop classes under the Ouopai*Jap namespace to create HTTP requests against ADO.NET Data Services, but this method is a little crude and provides no specific support for ADO.NET Data Services features. ADO.NET Data Services provides a command- line tool called @]p]Or_Qpeh, which you can use to automatically generate a client library specifically tailored to your data service. This client library uses the Ouopai*

@]p]*Oanre_ao*?heajp assembly, which forms the backbone of the ADO.NET Data Services client stack.

To use the @]p]Or_Qpeh tool, open a Visual Studio 2008 command prompt and point the tool at your data service. For example, the command @]p]Or_Qpeh+kqp6?heajp*_o+qne6

dppl6++hk_]hdkop+`]p]*or_ will point the tool at the given URI and generate a C# client library in a file named ?heajp*_o for use by your ASP.NET web application.

N**Note** Visual Studio 2008 also supports the generation of client- side code using the Add Service Reference feature. This provides a more user- friendly way of generating client proxies without leaving the IDE.

Clients generated using @]p]Or_Qpeh provide many benefits over using the basic Sa^?heajp and Sa^Namqaop classes. The first and most obvious benefit is that data service clients generate client code to represent the entity sets exposed by your data service. Because they are aware of the entities used by your service, data service clients can construct URI queries to make HTTP

requests with. This is extremely powerful because it means the client developer does not need to understand the syntax of ADO.NET Data Services queries. Moreover, the way the data

![Image 31](index-170_1.jpg)

C H A P T E R 5 N A S P . N E T A N D A J A X S O L U T I O N S

**165**

service client is designed means that querying these entities is executed using LINQ, providing a strongly typed queryable API with IntelliSense support familiar to all developers.

Data service clients make calls under the covers using Sa^?heajp and Sa^Namqaop classes.

They handle the construction of the correct URI and make HTTP requests asynchronously, ensuring that the client does not block threads unnecessarily. If the HTTP request causes the data service to throw an exception, the service will respond with the appropriate HTTP error number, and the client will throw a @]p]Oanre_aAt_alpekj, which can then be handled in code.

**EXERCISE 5- 1: CONSUMING A DATA SERVICE USING ASP.NET SERVER CONTROLS**

In this exercise, you will create a web page using ASP.NET that consumes a customer service built using ADO.NET

Data Services. The starting point for this exercise can be downloaded from the Apress web site (dppl6++sss*

]lnaoo*_ki+^kkg+okqn_a_kà); you’ll find it under Atan_eoa1-Op]np. This solution is a refactored version of the customer service solution built in Chapter 4\. The refactored service has been simplified; the architecture has been flattened, the SOAP endpoint removed, and the LINQ to SQL data layer swapped out for an ADO.NET Entity Framework data layer. The reason for these changes is to make the development of the client web pages clearer, and also to demonstrate a more fleshed out entity model for the client to consume. The Entity Framework data layer consumes a prebuilt customer SQL Server database contained in the =ll[@]p] folder of the web site. You will build on this solution throughout the exercises in the remainder of this chapter.

**1.**

Open the starting customer service solution in Visual Studio. Navigate to the service implementation project, which contains the service implementation for the data service, including the Entity Data Model it consumes.

Open the ?qopkianIkàh*aìt file to view the entity relationships exposed by the ADO.NET Entity Framework. These entities are shown in Figure 5-3.

**Figure 5-3.** *Entity model for customer service*

**166**

C H A P T E R 5 N A S P . N E T A N D A J A X S O L U T I O N S

**2.**

Note the relationships between the ?qopkian entity and the other entities: There is a one-to- many relationship between the Cajàn and ?qopkian entities and a one-to- many relationship between the O]hqp]pekj and ?qopkian entities. There is a many-to- many relationship between the ?qopkian and the =``naoo entities, and likewise between the ?qopkian and PahaldkjaJqi^an entities. For the many-to- many relationships, the conceptual model (shown in Figure 5-3) differs from the relational database model, where many-to- many relationships are normalized over several database tables. To view how the conceptual model is mapped to the data model, use the Model Browser and the Mapping Details windows.

**3.**

Open the web site sa^*_kjbec file and locate the 8_kjja_pekjOpnejco+: configuration section of the file. Change the file path in the connection string to ensure that the web site is pointing to the location of the customer database located in the =ll[@]p] folder of the web site.

**4.**

Right-click the ?qopkian@]p]Oanre_a*or_ host file in the web site, and select View In Browser to view the root URI of the data service. Copy this URI to the clipboard for the next step in this exercise. Try to query the service, retrieving all customers whose last name contains the text “smi” by appending

?qopkiano; behpan9oq^opnejckb$#oie#(H]opJ]ia% to the end of the address. The browser will respond by displaying an Atom feed of customers whose last name contains the letters “smi.” This tests that the service is working correctly. Note the web site port number as you may need to change the URI code in step 9 to reflect this.

**5.**

Right-click the ?heajp folder and choose Add ¢ New Website. Select the ASP.NET Web Site template and change the folder location to point to a folder within the root of the solution folder named =lnaoo*@]p]*

Oanre_ao*?qopkianOanre_a*?heajpSa^. This web site is separate from the data service host web site, because you are going to call the service as if it were remote from the client. This is a common scenario, but the additional reason why it makes sense for making server- side calls to data services is that you would not call into a local service server side; instead you would more likely make a direct call into the entities created using the ADO.NET Entity Framework.

**6.**

On the newly created client web site, right- click the root of the project and select Add Service Reference. Paste the service root URI from step 4 into the dialog box and click Go. After a few seconds, Visual Studio should show the data service endpoint named ?qopkianAjpepeao in the dialog box. Change the namespace to be ?qopkianIkàh and click OK. This will add the service reference to the web site under the =ll[Sa^Nabanaj_ao folder. Set the client web site as the startup project for the solution.

**7.**

Open the @ab]qhp*]olt web page created when the new web site was created. You are going to use this page to create a form that will search for customers by last name. Add an HTML heading element, a Patp>kt control, a >qppkj control, and CnèReas control to the form as shown in the following listing: 8!<L]caH]jcq]ca9?=qpkArajpSenaql9pnqa?kàBeha9@ab]qhp*]olt*_o Ejdanepo9[@ab]qhp!:

8@K?PULAdpihLQ>HE?Î)++S/?++@P@TDPIH-*,Pn]joepekj]h++AJ

Îdppl6++sss*s/*knc+PN+tdpih-+@P@+tdpih-)pn]joepekj]h*`p`Ï: 8dpihtihjo9dppl6++sss*s/*knc+-555+tdpih:

8da]`nqj]p9oanran:

8pepha:8+pepha:

8+da]`:

8^kù:

8bkniè9bkni-nqj]p9oanran:

C H A P T E R 5 N A S P . N E T A N D A J A X S O L U T I O N S

**167**

8èr:

8d-:Oa]n_dbkn_qopkiano^uh]opj]ia8+d-:

8]ol6Patp>ktE@9H]opJ]iaPatp>ktnqj]p9oanran:8+]ol6Patp>kt: 8]ol6>qppkjE@9Oa]n_d>qppkjnqj]p9oanranPatp9Ck+:

8]ol6CnèReasE@9?qopkianoCnèReasnqj]p9oanran:

8+]ol6CnèReas:

8+èr:

8+bkni:

8+^kù:

8+dpih:

**8.**

The text box will be used to enter search text, and when the user clicks the Go button, the search will be executed server side by calling the remote data service. To enable this, an event handler needs to be added to the >qppkj control’s ?he_g event, where you will execute the search. Switch the page to design view, select the >qppkj control, and switch the Properties window view to show events (if the Properties window is not shown, you can add it to the designer by navigating to the View menu and selecting Properties Window). Select the ?he_g event in the Properties window and double- click the event to generate a click event handler in the page’s code- behind class (the >qppkj’s markup will also be changed to tie the markup to the event handler).

**9.**

With the code bind class open, add a qoejc statement to the top of the class for the ?qopkianIkàh and Ouopai*@]p]*Oanre_ao*?heajp namespaces. Add a private variable to expose the customer entities from the data service, and a public read- only property to expose the ?qopkians as a Heop8?qopkian: collection. Navigate to the click event handler and add a call to a method you will create called >ej`@]p].

This method will contain the code to bind the data to CnèReas control using the ?qopkiano property to retrieve the collection of customers. Implement the ?qopkiano property by executing some LINQ code that will perform a search of customer entities where the text entered in the text box is contained in the customer’s h]opj]ia property. Note that the LINQ query used in the sample code uses the Atl]j` method to return the child O]hqp]pekj and Cajàn properties. These are not returned by default because they are not POCO properties, and you will use their data later in this exercise. The completed code for the entire page is shown in the following listing:

qoejcOuopai7

qoejcOuopai*?khha_pekjo*Cajane_7

qoejcOuopai*Hejm7

qoejcOuopai*Sa^7

qoejcOuopai*Sa^*QE7

qoejcOuopai*Sa^*QE*Sa^?kjpnkho7

qoejcOuopai*@]p]*Oanre_ao*?heajp7

qoejc?qopkianIkàh7

lq^he_l]npe]h_h]oo[@ab]qhp6Ouopai*Sa^*QE*L]ca

w

++Pdabkhhksejchejakb_kàlkejpopdà]p]oanre_aolnktu

++pkpdankkp`]p]oanre_aQNE*

++Ukqi]ujaàpk_d]jcapdaQNElknpjqi^an$-034%

++pkpdalknpukqn`]p]oanre_aeonqjjejckj*

**168**

C H A P T E R 5 N A S P . N E T A N D A J A X S O L U T I O N S

lner]pa?qopkianAjpepeaoajpepeao9jas?qopkianAjpepeao$jasQne$dppl6++

hk_]hdkop6-034+=lnaoo*@]p]*Oanre_ao*?qopkianOanre_a*Dkop+?qopkian@]p]Oanre_a*

or_%%7

lner]paHeop8?qopkian:_qopkiano7

lnkpa_pàrkèL]ca[Hk]`$k^fa_poajàn(Arajp=ncoa%

w

y

lnkpa_pàrkeÒa]n_d>qppkj[?he_g$k^fa_poajàn(Arajp=ncoa%

w

>ej`@]p]$%7

y

lner]parkè>ej`@]p]$%

w

++oappdà]p]okqn_apkpda_qopkianolnklanpu

++]j`^ej`pdacnèreaspkep

?qopkianoCnèReas*@]p]Okqn_a9?qopkiano7

?qopkianoCnèReas*@]p]>ej`$%7

y

lq^he_Heop8?qopkian:?qopkiano

w

cap

w

++kjhulklqh]papdeolnklanpubnkipdà]p]oanre_akj_a

++ejpdaheba_u_hakbpdal]ca

eb$_qopkiano9jqhh%

w

napqnj_qopkiano7

y

eb$opnejc*EoJqhhKnAilpu$H]opJ]iaPatp>kt*Patp%%

w

++napnearapda_khha_pekjkb_qopkiano_kilhapasepd

++Cajàn]jÒ]hqp]pekjnabanaj_alnklanpeaolklqh]pà

_qopkiano9$bnki_ejajpepeao*?qopkiano*Atl]j`$Cajàn%

*Atl]j`$O]hqp]pekj%

sdana_*H]opJ]ia

*?kjp]ejo$H]opJ]iaPatp>kt*Patp%

oaha_p_%*PkHeop$%7

y

![Image 32](index-174_1.jpg)

C H A P T E R 5 N A S P . N E T A N D A J A X S O L U T I O N S

**169**

napqnj_qopkiano7

y

y

y

**10.** Check the web site builds and view the @ab]qhp*]olt page in the browser. Enter some text (for example, **smi**) in the text box, and click the Go button. The browser will perform a postback, executing the click event handler and binding the results to the CnèReas control. Figure 5-4 shows the results as displayed in the web browser.

**Figure 5-4.** *Results from executing a customer search by last name* **11.** Having gotten the search working, you are now going to focus on changing the markup on the CnèReas control to improve presentation, and also enable editing of returned results. Close the browser and open the

@ab]qhp*]olt page in design view. Select the CnèReas control and click the > arrow in the top- right corner to expand the tasks pane. Click the Edit Columns link to bring up the Fields dialog box. Uncheck the Auto Generated Fields box and add five >kqj`Beah` columns, making the header text on each field Salutation, First Name, Last Name, Date Of Birth, and Gender, respectively. Set each @]p]Beah` property to be O]hqp]pekj*O]hqp]pekj@ao_nelpekj, BenopJ]ia, H]opJ]ia, @]paKb>enpd, and Cajàn*

CajànJ]ia, respectively. Set the @]p]Bkni]pOpnejc property of the @]paKb>enpd field to be w,6`y, representing a short date format.

**170**

C H A P T E R 5 N A S P . N E T A N D A J A X S O L U T I O N S

**12.** Because you have removed the ?qopkianÈ column, you need to track the key in the CnèReas so that the key is known when that CnèReas performs a postback. To do this, select the CnèReas and navigate to the @]p]GauJ]iao property in the Properties window. Enter the text **CustomerId** to track the ?qopkianÈ

property through postbacks.

**13.** Now you are going to enable editing in the CnèReas control. Switch back into design view in the

@ab]qhp*]olt page and again edit the columns from the task pane. Select each column in turn and click the “Convert this field into a TemplateField” link. This will turn each simple >kqj`Beah` column into a Pailh]paBeah` column, where you have much more control over formatting of the markup. In the CnèReas task pane, click the Edit Templates link to switch the designer view into template mode.

**14.** Within the ASP.NET markup, ensure the ID attributes of the Patp>kt controls used to edit the first name and last name are set to BenopJ]iaPatp>kt and H]opJ]iaPatp>kt, respectively. You need to do this so that the controls can be identified in code later using meaningful names.

**15.** Once in template design view, select the AèpEpaiPailh]pa for the @]paKb>enpd column from the Display drop- down. Delete the default Patp>kt control and add a ?]haj`]n from the toolbox pane. Change the ID of the control to be @]paKb>enpd?]haj`]n in the Properties window. Select Edit DataBindings from the ?]haj`]n control’s task pane and set the Oaha_pà@]pa and Reoe^ha@]pa property data binding expressions to be >ej`$#@]paKb>enpd#%.

**16.** Select the AèpEpaiPailh]pa for the O]hqp]pekj and Cajàn columns. Delete the Patp>kt control and add a H]^ah control. Again, edit the data bindings for this control, binding the Patp property to a binding expression of Ar]h$O]hqp]pekj*O]hqp]pekj@ao_nelpekj% and Ar]h$Cajàn*CajànJ]ia%.

**17.** End template editing and set the =qpkCajan]paAèp>qppkj property to pnqa from the Properties window. This adds an Edit button to each row on the CnèReas control.

**18.** Add a new H]^ah control to the markup. Name this control AnnknH]^ah and delete the default text in the Patp property. Set the Aj]^haReasOp]pa property of this control to b]hoa. You will use this label in code to write out the contents on an exception from the data service when an update fails. You disable view state because you don’t want the text of this label to persist from one postback to the next.

**19.** Use the events view of the Properties window to create event handlers on the CnèReas for NksAèpejc, NksQl`]pejc, and Nks?]j_ahhejcAèp events. These control event handlers are needed to place code to handle what happens when the Edit button is clicked on a row, and then what happens when the Update and Cancel button are clicked once in edit mode. You need to write code for these handlers because you are handling your data binding in code rather than using a data source control.

**20.** Append the event handlers created in the previous point to handle making updates to the data service via the service reference. Change the event handlers to include the code listed here: lnkpa_pàrkè?qopkianoCnèReas[NksAèpejc$k^fa_poajàn(

CnèReasAèpArajp=ncoa%

w

?qopkianoCnèReas*AèpEjàt9a*JasAèpEjàt7

>ej`@]p]$%7

y

C H A P T E R 5 N A S P . N E T A N D A J A X S O L U T I O N S

**171**

lnkpa_pàrkè?qopkianoCnèReas[NksQl`]pejc$k^fa_poajàn(

CnèReasQl`]paArajp=ncoa%

w

++cap]nabanaj_apkpdaaèpànksejpdacnèreas

CnèReasNksnks9?qopkianoCnèReas*NksoW?qopkianoCnèReas*AèpEjàtY7

eb$nks9jqhh""nks*NksPula99@]p]?kjpnkhNksPula*@]p]Nks%

w

++cappda_qopkianÈbknpdaaèpànks

++kqpkbpdà]p]gauo_khha_pekj

ejp_qopkianÈ9ejp*L]noa$?qopkianoCnèReas

*@]p]GauoWnks*@]p]EpaiEjàtY*R]hqa*PkOpnejc$%%7

++k^p]ejnabanaj_aopkaèppailh]pa_kjpnkhoqoejcbej`_kjpnkh

Patp>ktbenopJ]iaPatp>kt9nks

*Bej`?kjpnkh$BenopJ]iaPatp>kt%]oPatp>kt7

Patp>kth]opJ]iaPatp>kt9nks

*Bej`?kjpnkh$H]opJ]iaPatp>kt%]oPatp>kt7

?]haj`]n`]paKb>enpd?]haj`]n9nks

*Bej`?kjpnkh$@]paKb>enpd?]haj`]n%]o?]haj`]n7

eb$benopJ]iaPatp>kt9jqhh""h]opJ]iaPatp>kt9jqhh""

`]paKb>enpd?]haj`]n9jqhh%

w

++cappda_qopkianna_kn`^aejcaèpà

++bnkipdà]p]oanre_a^uepo_qopkianè

?qopkian_qopkian9$bnki_ejajpepeao*?qopkiano

*Atl]j`$Cajàn%*Atl]j`$O]hqp]pekj%

sdana_*?qopkianÈ99_qopkianEòaha_p_%*BenopKn@ab]qhp$%7

++ql`]papdalnklanpeaohk_]hhuqoejcpn]_gà_d]jcao

_qopkian*BenopJ]ia9benopJ]iaPatp>kt*Patp7

_qopkian*H]opJ]ia9h]opJ]iaPatp>kt*Patp7

_qopkian*@]paKb>enpd9`]paKb>enpd?]haj`]n*Oaha_pà@]pa7

ajpepeao*Ql`]paK^fa_p$_qopkian%7

pnu

w

++o]rapdapn]_gà_d]jcao^]_gpkpdà]p]oanre_a

@]p]Oanre_aNaolkjoanaolkjoa9ajpepeao*O]ra?d]jcao$%7

++osep_dpdacnèreaskqpkbaèpikà

++]j`na^ej`pdà]p]*

?qopkianoCnèReas*AèpEjàt9)-7

>ej`@]p]$%7

**172**

C H A P T E R 5 N A S P . N E T A N D A J A X S O L U T I O N S

y

_]p_d$@]p]Oanre_aNamqaopAt_alpekjat%

w

AnnknH]^ah*Patp9opnejc

*Bkni]p$Ql`]pejcna_kn`b]ehàsepdpdabkhhksejcannknw,y(

at*Iaoo]ca%7

y

y

y

y

lnkpa_pàrkè?qopkianoCnèReas[Nks?]j_ahejcAèp$k^fa_poajàn(

CnèReas?]j_ahAèpArajp=ncoa%

w

?qopkianoCnèReas*AèpEjàt9)-7

>ej`@]p]$%7

y

Take special note of the Ql`]pejc event handler. The handler uses the CnèReas’s event arguments passed into the event to obtain a reference to the row being edited. It uses the control’s @]p]EpaiEjàt property to retrieve the correct ?qopkianÈ from the @]p]Gauo array. It uses the Bej`?kjpnkh method (standard to all ASP.NET

controls) to return a reference to the templated controls used to edit the data. A call to the data service is made to return the original customer entity that is being edited including its child O]hqp]pekj and Cajàn entities.

This is needed because the web page is stateless, and on postback the original call to the service is lost. Once the properties of the _qopkian object are set to the edited data, the Ql`]paK^fa_p method is called to ensure that changes are tracked by the data service client. Finally, the O]ra?d]jcao method is called inside a pnu***_]p_d block, so that a @]p]Oanre_aNamqaopAt_alpekj can be caught if the update fails. The exception handler here writes the exception text to the AnnknH]^ah so that the user knows what the error is.

**21.** With the majority of the code now written, you can test that the application works and that updates are handled correctly by the service. You can debug the service while running the client by attaching the debugger to the web server that is running the service host while viewing the web site in the browser. This enables you to step through the business logic code that is contained in the change interceptor, called when inserts or updates are made to customer entities.

**22.** Assuming the application works, one final tweak to the user interface is to hide page flicker from the user by wrapping the main content that performs postbacks in an update panel. To do this, first add a O_nelpI]j]can control to the top of the form, setting its ID to O_nelpI]j]can. Cut all the original form content from the Oa]n_dPatp>kt control to the AnnknH]^ah control and paste it inside an Ql`]pa@]pa panel control containing a ?kjpajpPailh]pa element. The final markup for the web page is shown here: 8!<L]caH]jcq]ca9?=qpkArajpSenaql9pnqa?kàBeha9@ab]qhp*]olt*_o Ejdanepo9[@ab]qhp!:

8@K?PULAdpihLQ>HE?Î)++S/?++@P@TDPIH-*,Pn]joepekj]h++AJ

dppl6++sss*s/*knc+PN+tdpih-+@P@+tdpih-)pn]joepekj]h*`p`:

C H A P T E R 5 N A S P . N E T A N D A J A X S O L U T I O N S

**173**

8dpihtihjo9dppl6++sss*s/*knc+-555+tdpih:

8da]`nqj]p9oanran:

8pepha:8+pepha:

8+da]`:

8^kù:

8bkniè9bkni-nqj]p9oanran:

8èr:

8d-:Oa]n_dbkn_qopkiano^uh]opj]ia8+d-:

8]ol6O_nelpI]j]cannqj]p9oanranE@9O_nelpI]j]can+:

8]ol6Ql`]paL]jahnqj]p9oanranE@9?qopkianoQl`]paL]jah:

8?kjpajpPailh]pa:

8]ol6Patp>ktE@9H]opJ]iaPatp>ktnqj]p9oanran:8+]ol6Patp>kt: 8]ol6>qppkjE@9Oa]n_d>qppkjnqj]p9oanranPatp9Ck

kj_he_g9Oa]n_d>qppkj[?he_g+:

8]ol6CnèReasE@9?qopkianoCnèReasnqj]p9oanran

=qpkCajan]pa?khqijo9B]hoa

=qpkCajan]paAèp>qppkj9Pnqa

kjnks_]j_ahejcaèp9?qopkianoCnèReas[Nks?]j_ahejcAèp

kjnksaèpejc9?qopkianoCnèReas[NksAèpejc

kjnksql`]pejc9?qopkianoCnèReas[NksQl`]pejc

@]p]GauJ]iao9?qopkianÈ:

8?khqijo:

8]ol6Pailh]paBeah`Da]ànPatp9O]hqp]pekj:

8AèpEpaiPailh]pa:

8]ol6H]^ahE@9H]^ah2nqj]p9oanran

Patp9#8!Ar]h$O]hqp]pekj*O]hqp]pekj@ao_nelpekj%!:#:

8+]ol6H]^ah:

8+AèpEpaiPailh]pa:

8EpaiPailh]pa:

8]ol6H]^ahE@9H]^ah-nqj]p9oanran

Patp9#8!Ar]h$O]hqp]pekj*O]hqp]pekj@ao_nelpekj%!:#:

8+]ol6H]^ah:

8+EpaiPailh]pa:

8+]ol6Pailh]paBeah`:

8]ol6Pailh]paBeah`Da]ànPatp9BenopJ]ia:

8AèpEpaiPailh]pa:

8]ol6Patp>ktE@9BenopJ]iaPatp>kt

nqj]p9oanranPatp9#8!>ej`$BenopJ]ia%!:#:8+]ol6Patp>kt: 8+AèpEpaiPailh]pa:

8EpaiPailh]pa:

8]ol6H]^ahE@9H]^ah.nqj]p9oanran

Patp9#8!>ej`$BenopJ]ia%!:#:8+]ol6H]^ah:

8+EpaiPailh]pa:

8+]ol6Pailh]paBeah`:

**174**

C H A P T E R 5 N A S P . N E T A N D A J A X S O L U T I O N S

8]ol6Pailh]paBeah`Da]ànPatp9H]opJ]ia:

8AèpEpaiPailh]pa:

8]ol6Patp>ktE@9H]opJ]iaPatp>kt

nqj]p9oanranPatp9#8!>ej`$H]opJ]ia%!:#:8+]ol6Patp>kt: 8+AèpEpaiPailh]pa:

8EpaiPailh]pa:

8]ol6H]^ahE@9H]^ah/nqj]p9oanran

Patp9#8!>ej`$H]opJ]ia%!:#:8+]ol6H]^ah:

8+EpaiPailh]pa:

8+]ol6Pailh]paBeah`:

8]ol6Pailh]paBeah`Da]ànPatp9@]paKb>enpd:

8AèpEpaiPailh]pa:

8]ol6?]haj`]nE@9@]paKb>enpd?]haj`]n

nqj]p9oanranOaha_pà@]pa98!>ej`$#@]paKb>enpd#%!:

Reoe^ha@]pa98!>ej`$#@]paKb>enpd#%!::

8+]ol6?]haj`]n:

8+AèpEpaiPailh]pa:

8EpaiPailh]pa:

8]ol6H]^ahE@9H]^ah0nqj]p9oanran

Patp9#8!>ej`$@]paKb>enpd(w,6`y%!:#:

8+]ol6H]^ah:

8+EpaiPailh]pa:

8+]ol6Pailh]paBeah`:

8]ol6Pailh]paBeah`Da]ànPatp9Cajàn:

8AèpEpaiPailh]pa:

8]ol6H]^ahE@9H]^ah3nqj]p9oanran

Patp9#8!Ar]h$Cajàn*CajànJ]ia%!:#:8+]ol6H]^ah:

8+AèpEpaiPailh]pa:

8EpaiPailh]pa:

8]ol6H]^ahE@9H]^ah1nqj]p9oanran

Patp9#8!Ar]h$Cajàn*CajànJ]ia%!:#:8+]ol6H]^ah:

8+EpaiPailh]pa:

8+]ol6Pailh]paBeah`:

8+?khqijo:

8+]ol6CnèReas:

8^n+:

8]ol6H]^ahE@9AnnknH]^ahnqj]p9oanran

Aj]^haReasOp]pa9b]hoa:8+]ol6H]^ah:

8+?kjpajpPailh]pa:

8+]ol6Ql`]paL]jah:

8+èr:

8+bkni:

8+^kù:

8+dpih:

Through this exercise, you have created a web page that consumes a data service server side to perform read and update operations on the underlying data store. The page uses control events to handle edits to the data and an update panel to perform partial postbacks.

C H A P T E R 5 N A S P . N E T A N D A J A X S O L U T I O N S

**175**

**ASP.NET Security**

ASP.NET provides security mechanisms for authentication and authorization. Authentication is the process of identifying who a user is, and authorization is the process of defining what a user can do. ADO.NET Data Services relies on ASP.NET authentication and authorization in both the client and the service.

**Authentication**

**Authentication** is the process of identifying who a user is. There are three possible mechanisms for authenticating users in ASP.NET web sites: Windows authentication, Forms authentication, and Passport authentication.

**Windows authentication** uses the credentials of the logged- in Windows account to authenticate a user. The credentials are handed to the web server by the user’s browser if the browser is running the same domain as the web server. This enables certain integrated security scenarios, such as using the end user’s account as a login against SQL Server, enabling all users to be fully audited against server resources. Windows authentication is the authentication method of choice in scenarios where the end user is identified, trusted, and part of a Windows domain. Such scenarios include intranets, and the benefits to the end user are a seamless authentication experience based singularly around their Windows login.

In Internet- facing web sites, it is impossible to safely identify the end user, and thus if authentication is needed, it must occur using a different mechanism from Windows authentication. There are two mechanisms to authenticate users on Internet- facing web sites: Forms authentication and Passport authentication.

Forms authentication is the most common mechanism to authenticate users on Internet-facing sites. It requires a user to log on to a web site via a web form and authenticate against a custom membership store. Such login pages require a user to enter his username and password credentials (normally handled using a Hkcej control), which are then authenticated server side by ASP.NET. Once authenticated, ASP.NET returns a temporary cookie to the end user’s browser, identifying the user for further requests made during the user’s session.

During Forms authentication, the browser must authenticate a user against a membership store of known user accounts. This is achieved in ASP.NET by configuring a membership provider, accessible via the Iai^anodel API. The membership provider follows the ASP.NET

provider pattern used for various configurable data stores. The pattern enables the developer to choose a pluggable provider to use for authentication. Out of the box, ASP.NET comes with a OmhIai^anodelLnkreàn and an =_pera@ena_pknuIai^anodelLnkreàn for storing user credentials in SQL Server or Active Directory. It is also possible to write your own membership provider should neither of these options suffice, or download one of the many freely available samples from the Internet.

The final mechanism that ASP.NET supports for authenticating users is Passport authentication, where the user is identified by their Windows Live ID account (formerly known as a .NET Passport). In this scenario, the entire membership store is handled externally to your web site by Windows Live, including the login page used to authenticate the user.

**Authorization**

**Authorization** is the process of checking whether the authenticated user is allowed to execute the requested operation. In ASP.NET, authorization is defined in the web site’s configuration

**176**

C H A P T E R 5 N A S P . N E T A N D A J A X S O L U T I O N S

using a role- based security model. Roles enable you to specify actions that a user can fulfill, and then assign individual user accounts to one or more roles.

Similar to the Iai^anodelLnkreàn, ASP.NET also uses the provider pattern to store role- based data within the NkhaLnkreàn, accessible via the Nkhao API. ASP.NET provides a OmhNkhaLnkreàn implementation, where role- based data is stored in SQL Server, but again it is possible to write your own implementation if you do not want to store role- based data in SQL Server.

**Authentication and Authorization in ADO.NET Data Services** ADO.NET Data Services utilize the ASP.NET service compatibility feature of WCF, which enables all the ASP.NET security features to be usable from within ADO.NET Data Services.

Using the Iai^anodel and Nkhao APIs within query and change interceptors in a data service, you can use the same authentication and authorization semantics within your service as you would use within the rest of your web application.

**The ASP.NET AJAX Client- Side Model**

Using the server- side model in ASP.NET to make calls to ADO.NET Data Services through generated clients provides an easy-to- use method for calling data services, which supports server- centric web applications and remotely hosted web services. But for new web application developments designed with data services in mind, this is unlikely to be the most popular architecture for web application developers.

As mentioned at the beginning of this chapter, there will always be a need to execute logic server side in a web application that stores data in a database, because the database is a shared central data store that requires code to be executed against it. When you think about this statement with data services in mind, it becomes clear that there is little need for ASP.NET to execute server- side logic in addition to what a hosted data service will execute server side.

The advent of rich AJAX support within ASP.NET and Visual Studio provides web developers with an alternative architectural approach to developing web applications. This approach is much more client centric, relying heavily on the browser’s capabilities to execute logic in JavaScript and make requests to services such as ADO.NET data services directly from the browser using XMLHTTP.

The backbone of ASP.NET AJAX support is a feature- rich JavaScript library called the Microsoft AJAX Library. This library is the core client- side framework used by ASP.NET web pages. The framework layers the following important features to standard JavaScript: s !PSEUDOOBJECTORIENTEDMODEL for JavaScript, including inheritance and namespaces to promote code reuse and organization

s !NOBJECTCREATION and disposal system based around prototypes that provides a memory- efficient way to construct objects with event handlers on the browser s !FRAMEWORK for creating client- side controls and behaviors to create richer user experiences in a maintainable fashion

s !BROWSERCOMPATIBILITYLAYER that abstracts the differences between modern browsers for common requirements

C H A P T E R 5 N A S P . N E T A N D A J A X S O L U T I O N S

**177**

s !COMMONMETHOD for making XMLHTTP requests to services such as ADO.NET Data Services

s !N!0)FORSIMPLIFYINGCOMMON*AVA3CRIPTCODEISSUESSUCHASBROWSERHISTORY

The Microsoft AJAX library supports modern versions of Internet Explorer, Firefox, and Safari across Windows XP SP2, Windows Vista, and Apple OSX (see Table 5-4).

**Table 5-4.** *Browsers Supported by the*

*Microsoft AJAX Library*

**Supported Browser**

Microsoft Internet Explorer 6.0 and later

Mozilla Firefox 1.5 and later

Opera 9.0 and later

Apple Safari 2.0 and later

**Common AJAX Library Namespaces**

The Microsoft AJAX Library contains a rich client- side framework for working in JavaScript with the browser and the HTML DOM. Table 5-5 lists some of the most important classes in the framework and explains their purpose.

**Table 5-5.** *Common Microsoft AJAX Library Classes* **Class**

**Purpose**

Ouo*=llhe_]pekj

Creates client- side controls and behaviors and man-

ages their events

Ouo*Opnejc>qehàn

Builds up a string by appending variables to the

object

Ouo*@a^qc

Provides client- side debugging information

Ouo*?kilkjajp

Represents the base class for ?kjpnkh and >ad]rekn

classes

Ouo*Jap*Sa^Namqaop

Encapsulates the call to make an XMLHTTP request

Ouo*Oane]hev]pekj*F]r]O_nelpOane]hevan

Serializes and deserializes JavaScript to JSON

Ouo*Oanre_ao*=qpdajpe_]pekjOanre_a

Provides AJAX support for Forms authentication

Ouo*Oanre_ao*LnkbehaOanre_a

Provides AJAX support for ASP.NET Lnkbeha

Ouo*QE*>ad]rekn

Creates a component that attaches behavior to an

HTML element

Ouo*QE*?kjpnkh

Creates a control that encapsulates rendering HTML

Ouo*QE*@kiAhaiajp

Provides static methods to manipulate the HTML

DOM

Working with the Microsoft AJAX library in JavaScript is straightforward. The library uses a default entry point for your code to run in a function called l]caHk]`$%, which is similar in concept to the page load event in the ASP.NET server- side page life cycle. Objects are created using the namespaces listed previously.

**178**

C H A P T E R 5 N A S P . N E T A N D A J A X S O L U T I O N S

The AJAX library also includes shortcuts to commonly used JavaScript methods. For example, cap is used as a shortcut to the capAhaiajp>uÈ$% method. Another shortcut of note is _na]pa, which is used to correctly instantiate objects that inherit Ouo*?kilkjajp. The _na]pa function ensures that all event wiring is correctly created and disposed of once the component is finished with.

**Introducing the Script Manager**

ASP.NET provides a server- side control called the script manager. This is a nonvisual control that enables developers to wire up JavaScript libraries and service references to a web page using ASP.NET markup. The script manager is an important part of the ASP.NET client- side model, because it hides the complexities associated with loading scripts external to the page.

Correct use of the script manager also ensures that downloaded scripts are cached by the browser, greatly improving the performance of your web application.

Listing 5-1 shows a web page with the script manager markup set to reference the ADO.NET

Data Services script library.

**Listing 5-1.** *ASP.NET Script Manager Markup*

8]ol6O_nelpI]j]cannqj]p9oanranE@9O_nelpI]j]can:

8O_nelpo:

8]ol6O_nelpNabanaj_aL]pd9z+=ll[O_nelpo+@]p]Oanre_a*à^qc*fo+: 8+O_nelpo:

8+]ol6O_nelpI]j]can:

**SCRIPT#**

Script# is a project envisaged by Nikhil Kothari, freely available to download from dppl6++lnkfa_po*

jegdehg*jap+O_nelpOd]nl+. The tool enables C# developers to write code using Visual Studio, but compile the code into JavaScript rather than MSIL. The main benefit of this approach is that developers gain all the normal benefits of a true object- oriented language like C#, and are therefore able to more productively produce JavaScript than if they were to manually write JavaScript. The JavaScript created is designed to work with ASP.NET AJAX, and the compiler produces both debug and release versions of the code, one with comments and whitespace and the other with the JavaScript stripped down to its smallest download size.

Script# proposes an interesting paradigm for web development, where JavaScript is considered to be the intermediate language of the browser. The tool is widely used by many web developers, and for complex AJAX applications it is a must to curtail the negative aspects of developing using JavaScript.

**The Importance of Retail Mode**

During development of AJAX solutions, debug script libraries are used to develop AJAX web pages so that the JavaScript is humanly readable. Debug versions of scripts are helpful during development because they enable developers to step through the code and diagnose problems. These debug scripts are therefore verbose, because they contain whitespace, which

C H A P T E R 5 N A S P . N E T A N D A J A X S O L U T I O N S

**179**

increases the file size downloaded by the browser. When in production, you should use the nondebug versions of script libraries, which have had all comments and whitespace removed.

If you are developing your own script libraries, this is one benefit of developing your JavaScript using Script#.

In addition to using production versions of script libraries, you should also ensure that your production web servers are running using retail mode. **Retail mode** is a setting in the i]_deja*_kjbec file (under the deployment element) that when set to pnqa overrides various web config settings, such as tracing and debugging switches. More importantly for AJAX developers, it is the only way of ensuring that the JavaScript libraries used by your web application are cached by the browser. In other words, if you do not turn retail mode on in your production web servers, the JavaScript libraries used across multiple pages of your web site will be downloaded by every page request made to your web server. You have been warned!

**Calling ADO.NET Data Services Using the Microsoft AJAX**

**Library**

Currently, the Microsoft AJAX library does not provide ADO.NET Data Services support out of the box with ASP.NET 3.5, but fear not, because support is available in the form of a JavaScript library freely available from CodePlex at dppl6++sss*_kàlhat*_ki+]oljap+

Naha]oa+Lnkfa_pNaha]oao*]olt;Naha]oaÈ9-//13\. This client- side API lives under the Ouo*@]p] namespace, enabling you to make AJAX calls to ADO.NET Data Services from within JavaScript. In order to make calls to ADO.NET Data Services, you must reference this script library using the script manager. The library works by wrapping the Ouo*Jap*Sa^Namqaop class, which handles calls to XMLHTTP for you in a cross- browser compatible fashion.

To call a data service, you need to instantiate a Ouo*@]p]*@]p]Oanre_a object that references the root URI of your service. Once created, you use this object to create queries against your data service using the @]p]Oanre_a*mqanu method.

The mqanu method takes four arguments: The first is a string representing the suffix to the root URI of your service (this is your specific query). The second argument is a callback function that will be called on a successful response from your data service. The third argument is a callback function that will be called on an error response from your data service. The final optional argument is a user context object representing the user context state. Listing 5-2

shows an example of consuming a data service from JavaScript using the AJAX library (this code is used in Exercise 5- 2 later in the chapter).

**Listing 5-2.** *Example Function in JavaScript Calling a Data Service* bqj_pekj`kOa]n_d$%w

++cappdaahaiajp^uè_]hhaÒa]n_dPatp>kt

r]noa]n_dPatp>kt9 cap$Oa]n_dPatp>kt%7

r]noa]n_dPatp9oa]n_dPatp>kt*r]hqa7

eb$oa]n_dPatp*hajcpd:,%w

++_na]pa]nabanaj_apkpdà]p]oanre_a

r]nor_9jasOuo*@]p]*@]p]Oanre_a$?qopkian@]p]Oanre_a*or_%7

![Image 33](index-185_1.jpg)

**180**

C H A P T E R 5 N A S P . N E T A N D A J A X S O L U T I O N S

++mqanupdà]p]oanre_a(napqnjejc_qopkianosdkoah]opj]ia_kjp]ejopda oa]n_dpatp(ej_hqèjccajàn]jò]hqp]pekjnabanaj_alnklanpeaoejpdanaoqhpo*

or_*mqanu$Opnejc*bkni]p$+?qopkiano; behpan9oq^opnejckb$#w,y#(H]opJ]ia%"

atl]j`9Cajàn(O]hqp]pekj(oa]n_dPatp%(kjoq__aoo(kjb]ehqna%7

y

ahoaw

`]p]?kjp]ejan*ejjanDPIH9#Lha]oaajpan]h]opj]ia#7

y

y

The success callback function referenced by the @]p]Oanre_a*mqanu method consists of three arguments: the first is the result object, the second is the data service context, and the final argument is the service operation (this is a query string on the end of the URI). The result object contains the entities returned in the response from the data service request. The Ouo*@]p]*@]p]Oanre_a client library automatically sets the HTTP Accept header on the request to JSON, ensuring that the response is in JSON format native to JavaScript. This JSON object is the result object you are able to work with in the success callback. You can use the data contained in the result object in JavaScript to manipulate the HTML DOM and render data in markup (see Figure 5-5).

**End-User PC**

**Web Server**

**Browser**

**Web Site**

User enters URI

HTTP GET Request

1.

Page.aspx

Page.aspx

HTML Response

User clicks button

HTTP GET Request

2.

XMLHTTP

JSON Response

Service.svc

**Figure 5-5.** *ASP.NET AJAX client- side model using XMLHTTP*

**Binding Data**

The current version of the Microsoft AJAX library that comes out of box with ASP.NET 3.5 does not provide native support for data binding in the same vein that the server- side model does.

This means that you need to manually write JavaScript code to render HTML elements into the DOM or rely on third- party solutions to the problem.

C H A P T E R 5 N A S P . N E T A N D A J A X S O L U T I O N S

**181**

Fortunately, the ASP.NET team has provided a solution via an ASP.NET AJAX preview release available from CodePlex. At the time of writing the current version of the preview release is ASP.NET AJAX 4.0 Preview 2. This is likely to progress over the next 12 months, but you can get the latest information from the ASP.NET CodePlex site at dppl6++sss*_kàlhat*

_ki+]oljap. While there are no guarantees on what features contained in this preview will make it into the next version of ASP.NET, it is likely that the data binding features demonstrated will evolve into native support over time.

Using this preview library, you are able to template HTML markup in a similar fashion to how you would treat server- side data bound controls. This creates much cleaner client- side JavaScript with a separation of concerns between markup and the data returned from the data service. Listing 5-3 shows the syntax of a template in HTML (this code is used in Exercise 5- 2, which follows).

**Listing 5-3.** *Sample Template HTML*

8èrè9@]p]Pailh]pa_h]oo9Ïouo)pailh]paÏ:

8d/:?qopkianÈww?qopkianÈyy8+d/:

J]ia68ol]j:wwO]hqp]pekj@ao_nelpekj'##'BenopJ]ia'##'H]opJ]iayy8+ol]j: 8^n+:

@]pakb>enpd68ol]j:ww@]paKb>enpd*bkni]p$#II+``+uuuu#%yy8+ol]j:8^n+: Cajàn68ol]j:wwCajànJ]iayy8+ol]j:8^n+:

8+èr:

This template HTML is used by the Ouo*QE*Pailh]pa class as a cookie cutter to generate HTML for each item in the collection. The key JavaScript to execute databinding against this template is shown in Listing 5-4 (this code is used in Exercise 5- 2, which follows).

**Listing 5-4.** *JavaScript code to handle templating.*

++cappdapailh]paahaiajp^uè_]hhà@]p]Pailh]paqoejc capodknp_qpbqj_pekj r]npailh]pa9jasOuo*QE*Pailh]pa$ cap$@]p]Pailh]pa%%7

***

++hkklnkqjòa]n_dnaoqhpo(_na]pejcejop]j_aokbpdapailh]paejpda

++`]p]_kjp]ejanahaiajp

bkn$r]ne9,7e8naoqhp*hajcpd7e''%w

pailh]pa*_na]paEjop]j_a$`]p]?kjp]ejan(

w

?qopkianÈ6naoqhpWeY*?qopkianÈ(

BenopJ]ia6naoqhpWeY*BenopJ]ia(

H]opJ]ia6naoqhpWeY*H]opJ]ia(

CajànJ]ia6naoqhpWeY*Cajàn*CajànJ]ia(

O]hqp]pekj@ao_nelpekj6naoqhpWeY*O]hqp]pekj*O]hqp]pekj@ao_nelpekj(

@]paKb>enpd6naoqhpWeY*@]paKb>enpd

y%7

**182**

C H A P T E R 5 N A S P . N E T A N D A J A X S O L U T I O N S

**EXERCISE 5- 2: CONSUMING A DATA SERVICE USING ASP.NET AJAX**

In this exercise, you will take the starting service used at the beginning of the previous exercise and employ the client- centric model in ASP.NET AJAX to consume a private data service. The page you will develop will enable you to call the data service to search for customers by their last name. You will call the service using the data service AJAX library and bind the JSON response to the HTML DOM in JavaScript, rendering HTML on the browser. The code for this exercise can be downloaded from the Apress web site (dppl6++sss*]lnaoo*_ki+^kkg+

okqn_a_kà); you’ll find it under atan_eoa1) 2.

**1.**

Open the starting solution in Visual Studio and check that it is running, much as you did at the beginning of Exercise 5- 1.

**2.**

Add a folder to the web site named =ll[O_nelpo. In this folder, place the scripts downloaded from CodePlex for both the data service library and the templates library (namely @]p]Oanre_a*à^qc*fo and Ie_nkokbp=f]tPailh]pao*à^qc*fo). Remember to include both the debug and release versions of these scripts in the folder.

**3.**

Right-click the web site and select Add ¢ New Item from the menu. Choose Web Form from the templates list and name the page @ab]qhp*]olt. Repeat the process, this time adding the Style Sheet template to the web site. Call the style sheet _kiikj*_oo.

**4.**

Open the @ab]qhp*]olt file. You will now add the core HTML markup to the page. Drag the _kiikj*_oo file into the header section on the HTML to create a link element pointing the page to the style sheet. Add a header element, two input elements (one text box and one button), and a div element.

Add a O_nelpI]j]can server control to the page with two script references pointing to each of the two script libraries added to the =ll[O_nelpo folder. The resultant markup is as follows: 8!<L]caH]jcq]ca9?=qpkArajpSenaql9pnqa?kàBeha9@ab]qhp*]olt*_o Ejdanepo9[@ab]qhp!:

8@K?PULAdpihLQ>HE?Î)++S/?++@P@TDPIH-*,Pn]joepekj]h++AJ

dppl6++sss*s/*knc+PN+tdpih-+@P@+tdpih-)pn]joepekj]h*`p`:

8dpihtihjo9dppl6++sss*s/*knc+-555+tdpih:

8da]`nqj]p9oanran:

8pepha:Oa]n_d_qopkiano^uh]opj]ia8+pepha:

8hejgdnab9_kiikj*_oonah9opuhaodaappula9patp+_oo+:

8+da]`:

8^kù:

8bkniè9bkni-nqj]p9oanran:

8d-:Oa]n_d_qopkiano^uh]opj]ia8+d-:

8èr:

8]ol6O_nelpI]j]cannqj]p9oanranE@9O_nelpI]j]can:

8O_nelpo:

8]ol6O_nelpNabanaj_a

L]pd9z+=ll[O_nelpo+@]p]Oanre_a*à^qc*fo+:

8]ol6O_nelpNabanaj_a

C H A P T E R 5 N A S P . N E T A N D A J A X S O L U T I O N S

**183**

L]pd9z+=ll[O_nelpo+Ie_nkokbp=f]tPailh]pao*à^qc*fo+:

8+O_nelpo:

8+]ol6O_nelpI]j]can:

8ejlqpè9Oa]n_dPatp>ktpula9patp+:

8ejlqpè9Oa]n_d>qppkjpula9^qppkjr]hqa9Ck+:

8èrè9@]p]?kjp]ejan:

8+èr:

8+èr:

8+bkni:

8+^kù:

8+dpih:

**5.**

Now that you have created the core markup, you need to wire it up to the data service using JavaScript. On the button input element add an event handler to handle the _he_g event, pointing the event to a JavaScript function called kjoa]n_d_he_g$%. To do this, add the code kj_he_g9kjoa]n_d_he_g$%7 to the input element. Below the end HTML element, create a script element, adding the kjoa]n_d_he_g$% function.

Point this function to another function named `kOa]n_d$%. Add a l]caHk]` function, which will be called automatically by ASP.NET AJAX once the page has loaded. Create a variable here that gets a reference (using the cap function) to the div element named @]p]?kjp]ejan. The JavaScript code so far should look as follows:

8o_nelppula9patp+f]r]o_nelp:

r]n`]p]?kjp]ejan7

bqj_pekjl]caHk]`$%w

++cappdaahaiajp^uè_]hhà@]p]?kjp]ejan

qoejc capodknp_qpbqj_pekj

`]p]?kjp]ejan9 cap$@]p]?kjp]ejan%7

y

bqj_pekjkjoa]n_d_he_g$%w

`kOa]n_d$%7

y

bqj_pekj`kOa]n_d$%w

y

8+o_nelp:

**6.**

So far you have created the skeleton markup and JavaScript functions that will be called when the search button’s _he_g event is handled by the browser. Now you need to add code to thèkOa]n_d function to execute the search against the data service. You will get a reference to the text box input element to obtain the value of the text entered, and then call the data service using the Ouo*@]p]*@]p]Oanre_a object. Because the data service is private to the web site (it has to be because of security limitations using XMLHTTP), you reference the root URI using a relative path. Once you have a reference to the service, you can execute a query off of this root URI. You are going to execute a query against

**184**

C H A P T E R 5 N A S P . N E T A N D A J A X S O L U T I O N S

+?qopkiano; behpan9oq^opnejckb$#w,y#(H]opJ]ia%" atl]j`9Cajàn(O]hqp]pekj. This URI queries all customers, where the customer last name contains the text entered in the text box. Notice the atl]jàrgument; request that the ?qopkian entity is also returned with the Cajàn and O]hqp]pekj entities so that you can display this information to the user. The amended `kOa]n_d function is as follows: bqj_pekjkjoq__aoo$naoqhp(_kjpatp(klan]pekj%w

y

bqj_pekjkjb]ehqna$annkn(_kjpatp(klan]pekj%w

y

bqj_pekj`kOa]n_d$%w

++cappdaahaiajp^uè_]hhaÒa]n_dPatp>kt

r]noa]n_dPatp>kt9 cap$Oa]n_dPatp>kt%7

r]noa]n_dPatp9oa]n_dPatp>kt*r]hqa7

eb$oa]n_dPatp*hajcpd:,%w

++_na]pa]nabanaj_apkpdà]p]oanre_a

r]nor_9jasOuo*@]p]*@]p]Oanre_a$?qopkian@]p]Oanre_a*or_%7

++mqanupdà]p]oanre_a(napqnjejc_qopkianosdkoah]opj]ia

++_kjp]ejopdaoa]n_dpatp(ej_hqèjccajàn]jò]hqp]pekj

++nabanaj_alnklanpeaoejpdanaoqhpo*

or_*mqanu$Opnejc*bkni]p$+?qopkiano; behpan9oq^opnejckb$#w,y#(

H]opJ]ia%" atl]j`9Cajàn(O]hqp]pekj(oa]n_dPatp%(kjoq__aoo(kjb]ehqna%7

y

ahoaw

`]p]?kjp]ejan*ejjanDPIH9#Lha]oaajpan]h]opj]ia#7

y

y

**7.**

Notice the preceding code includes two callback functions in the query method: kjoq__aoo and kjb]ehqna.

These functions handle the response from the data service, when the response is successful or an exception has occurred. To handle the success function, you are going to use the template library to template some HTML to repeat for each item returned in the result array. Before you write the JavaScript, you need to append your HTML template to the markup. Between the Search button input element and the div element, add a new div element named @]p]Pail]pa. Set the element’s _h]oo attribute to ouo)pailh]te.

This is the name of the CSS class you will use to hide the template markup in the browser. Make the

@]p]Pailh]pa div element contain the markup shown here:

8èrè9@]p]Pailh]pa_h]oo9Ïouo)pailh]paÏ:

8d/:?qopkianÈww?qopkianÈyy8+d/:

J]ia68ol]j:wwO]hqp]pekj@ao_nelpekj'##'BenopJ]ia'##

'H]opJ]iayy8+ol]j:8^n+:

@]pakb>enpd68ol]j:ww@]paKb>enpd*bkni]p$#II+``+uuuu#%yy 8+ol]j:8^n+:

Cajàn68ol]j:wwCajànJ]iayy8+ol]j:8^n+:

8+èr:

C H A P T E R 5 N A S P . N E T A N D A J A X S O L U T I O N S

**185**

**8.**

The template HTML created in the previous step is used by the Pailh]pa class in JavaScript to render the HTML layout repeatedly for each item of data returned by the service. The special syntax contained in this markup to identify where to bind the data is indicated by the variables contained in double brackets (for example, wwR]ne]^hayy). These special tags are used by the template engine and are swapped out for data when the code runs.

**9.**

You need to create the

ouo)pailh]pa class that the template engine uses to hide the template from a user’s view. Open the _kiikj*_oo class and add the following CSS class definition:

*ouo)pailh]pa

w

reoe^ehepu6dèàj7

èolh]u6jkja7

y

**10.** Now that you have fully defined the template in markup and CSS, you need to add some JavaScript code to the kjoq__aoo function to use the template markup, rendering the output into the @]p]?kjp]ejan div element. You instantiate the Ouo*QE*Pailh]pa class, giving it a reference to the template div element.

You then iterate over the result array (the objects returned in the JSON response from the data service) and use the template object to bind the data in the result array to the template markup. You also need to add code to handle the kjb]ehqna callback from the data service in case the query fails. The final code for the kjoq__aoo and kjb]ehqna functions is shown in the following code: bqj_pekjkjoq__aoo$naoqhp(_kjpatp(klan]pekj%w

++cappdapailh]paahaiajp^uè_]hhà@]p]Pailh]pa

++qoejc capodknp_qpbqj_pekj

r]npailh]pa9jasOuo*QE*Pailh]pa$ cap$@]p]Pailh]pa%%7

`]p]?kjp]ejan*ejjanDPIH9##7

eb$naoqhp*hajcpd:,%w

++hkklnkqjòa]n_dnaoqhpo(_na]pejcejop]j_aokbpda

++pailh]paejpdà]p]_kjp]ejanahaiajp

bkn$r]ne9,7e8naoqhp*hajcpd7e''%w

pailh]pa*_na]paEjop]j_a$`]p]?kjp]ejan(

w

?qopkianÈ6naoqhpWeY*?qopkianÈ(

BenopJ]ia6naoqhpWeY*BenopJ]ia(

H]opJ]ia6naoqhpWeY*H]opJ]ia(

CajànJ]ia6naoqhpWeY*Cajàn*CajànJ]ia(

O]hqp]pekj@ao_nelpekj6naoqhpWeY

*O]hqp]pekj*O]hqp]pekj@ao_nelpekj(

@]paKb>enpd6naoqhpWeY*@]paKb>enpd

y%7

y

y

ahoaw

`]p]?kjp]ejan*ejjanDPIH9#Jkna_knònapqnjà#7

y

![Image 34](index-191_1.jpg)

**186**

C H A P T E R 5 N A S P . N E T A N D A J A X S O L U T I O N S

y

bqj_pekjkjb]ehqna$annkn(_kjpatp(klan]pekj%w

++d]j`hà]p]oanre_ab]ehqna

r]n`]p]?kjp]ejan9 cap$@]p]?kjp]ejan%7

`]p]?kjp]ejan*ejjanDPIH9#Annknnapnearejc_qopkiano#7

y

**11.** With the code to call the service and bind the response data complete, you can now view the web page in the browser. In the text box, enter **smi** and click the Go button. An AJAX call will be made to the data service, and the JSON response will be bound to the HTML template, rendering repeating customers in the browser.

Figure 5-6 shows the result of executing this search in the browser.

**Figure 5-6.** *Results of executing the customer search by last name using client- side AJAX*

**12.** Visual Studio 2008 treats JavaScript as a first- class language, providing debugging support for developing AJAX applications in a similar way to debugging server- side ASP.NET code. It is useful to try this out against this web page to see the response data from the data service. To enable this, you must first check the settings in Internet Explorer. Go to Tools ¢ Internet Options ¢ Advanced and ensure that the Disable Script Debugging options are unchecked. Place a breakpoint on the first line of code within the kjoq__aoo function on the page. Run the site (without debugging) normally and while the browser is open, switch to Visual Studio and go to Debug ¢ Attach to process. Attach to the eatlhknan*ata process and then switch to the

![Image 35](index-192_1.jpg)

C H A P T E R 5 N A S P . N E T A N D A J A X S O L U T I O N S

**187**

browser and execute a customer search on the web page. Once the search has completed, Visual Studio will hit the breakpoint as normal. Visual Studio provides a O_nelp@k_qiajpo folder in Solution Explorer that contains the complete set of JavaScript libraries running on the page that you debug. Figure 5-7 shows a QuickWatch window on the naoqhpo array with the object graph returned from JSON response.

**Figure 5-7.** *Evaluating the response from the data service in Visual Studio by debugging* *JavaScript*

In this exercise, you have created a web page that uses client- side AJAX techniques to call a data service and bind its response data to HTML markup.

**Public and Private Services**

One important concept to consider when developing web applications using a client- centric model is whether the services you plan to consume are private or public. If you are consuming third- party services, this decision is made for you; they are public services hosted elsewhere on the Internet using a different domain. This creates the need to make a **cross- domain** HTTP

request to a service, where your web site is running under a different domain from the web service you want to call. For security reasons, XMLHTTP does not allow cross- domain HTTP

requests.

Private services are services that cannot be called by other third parties across the Internet, because they have been secured to only be consumed by their intended client web application. In many scenarios, private services are very desirable; for example, if you are developing a web application in AJAX that will consume a data service containing personal information, you need to ensure that no third party can consume your service. The easiest way to solve this

![Image 36](index-193_1.jpg)

![Image 37](index-193_2.jpg)

**188**

C H A P T E R 5 N A S P . N E T A N D A J A X S O L U T I O N S

scenario is to host your data service in the same web site (and domain) as the front- end application and lock down the access permissions of the service using ASP.NET security.

Alternatively, you may want to intentionally expose your data service over the Internet for public consumption by third parties. Public- facing web services, such as those discussed in Chapter 6, enable mashup scenarios by third- party consumers. In these scenarios, you may choose to create a data service in a separate host web site to your consuming client, which is under a different domain. Such a scenario causes the same cross- domain issues encountered when calling any other public- facing web service.

The solution to calling a service outside the domain of your web site is to implement a cross- domain proxy service, otherwise known as a **bridge**. The bridge pattern involves your creating a private service under your web site’s domain that acts as an intermediary to the endpoint you wish to call. The bridging service will make an HTTP request on the server to the service you wish to call. If you are developing the public facing service using ADO.NET Data Services, the bridge will use the same autogenerated .NET client library discussed during the server- side section of this chapter. This pattern is illustrated in Figure 5-8.

**End-User PC**

**Web Server**

**Browser**

**Web Site**

**Service Host**

User enters URI

HTTP GET Request

1.

Page.aspx

Page.aspx

.dll

HTML Response

User clicks button

HTTP GET Request

HTTP GET Request

2.

XMLHTTP

JSON Response

CrossDomainProxy.svc

ATOM Response

Service.svc

**Figure 5-8.** *Implementing a cross- domain proxy pattern for XMLHTTP requests to remote services* ADO.NET Data Services does not support the creation of cross- domain bridges out of the box, so you will need to rely on WCF to create the bridge and then implement a data service client within the bridge’s service implementation. In WCF you can create an ASP.NET

AJAX–enabled endpoint using Sa^Dppl>ejèjc and JSON serialization.

Using WCF to create an AJAX- enabled endpoint for a bridge service involves creating service contracts and data contracts like any traditional SOAP- based WCF service. This means that your bridge will be verb based like a SOAP service rather than the noun- based approach of a data service endpoint. The service will be exposed through a Sa^Dppl>ejèjc and will use the Ouopai*Oanre_aIkàh*=_per]pekj*Sa^O_nelpOanre_aDkopB]_pknu in the >nèca*or_dkop file.

C H A P T E R 5 N A S P . N E T A N D A J A X S O L U T I O N S

**189**

This host factory enables consumption of a WCF service using JavaScript in AJAX scenarios.

The full host declaration in the host file reads as follows: 8!<Oanre_aDkopH]jcq]ca9?@a^qc9pnqaOanre_a9>nècaOanre_a

?kà>adej`9z+=ll[?kà+>nèca*_o

B]_pknu9Ouopai*Oanre_aIkàh*=_per]pekj*Sa^O_nelpOanre_aDkopB]_pknu!: The service operations of the bridge service need to apply the Sa^Cap or Sa^Ejrkga attribute to specify the HTTP verb to use and set the message format to JSON for easy consumption in JavaScript.

Listing 5-5 shows an example service implementation for a WCF bridge service that exposes one service operation called Cap?qopkiano>uH]opj]ia. The code uses an ADO.NET

Data Services proxy to forward the call on to a public data service.

**Listing 5-5.** *Example Bridge Service That Consumes an ADO.NET Data Service* qoejcOuopai7

qoejcOuopai*Hejm7

qoejcOuopai*Jap7

qoejcOuopai*Nqjpeia*Oane]hev]pekj7

qoejcOuopai*Oanre_aIkàh7

qoejcOuopai*Oanre_aIkàh*=_per]pekj7

qoejcOuopai*Oanre_aIkàh*Sa^7

qoejcOuopai*?khha_pekjo*Cajane_7

qoejcOuopai*@]p]*Oanre_ao*?heajp7

qoejc?qopkianIkàh7

W@]p]?kjpn]_pY

lq^he__h]oo?qopkianIkàh

w

W@]p]Iai^anY

lq^he_ejpÈwcap7oap7y

W@]p]Iai^anY

lq^he_opnejcBenopJ]iawcap7oap7y

W@]p]Iai^anY

lq^he_opnejcH]opJ]iawcap7oap7y

W@]p]Iai^anY

lq^he_@]paPeia@]paKb>enpdwcap7oap7y

W@]p]Iai^anY

lq^he_O]hqp]pekjIkàhO]hqp]pekjwcap7oap7y

W@]p]Iai^anY

lq^he_CajànIkàhCajànwcap7oap7y

y

W@]p]?kjpn]_pY

lq^he__h]ooCajànIkàh

w

W@]p]Iai^anY

lq^he_opnejcÈwcap7oap7y

**190**

C H A P T E R 5 N A S P . N E T A N D A J A X S O L U T I O N S

W@]p]Iai^anY

lq^he_opnejcJ]iawcap7oap7y

y

W@]p]?kjpn]_pY

lq^he__h]ooO]hqp]pekjIkàh

w

W@]p]Iai^anY

lq^he_ejpÈwcap7oap7y

W@]p]Iai^anY

lq^he_opnejc@ao_nelpekjwcap7oap7y

y

WOanre_a?kjpn]_p$J]iaol]_a9dppl6++iusa^oepa*_ki*oanre_ao+%Y

W=olJap?kil]pe^ehepuNamqenaiajpo$NamqenaiajpoIkà9

=olJap?kil]pe^ehepuNamqenaiajpoIkà*=hhksà%Y

lq^he__h]oo>nècaOanre_a

w

++Pdabkhhksejchejakb_kàlkejpopdà]p]oanre_aolnktu

++pkpdankkp`]p]oanre_aQNE*

++Ukqi]ujaàpk_d]jcapdaQNElknpjqi^an$-034%pkpdalknp

++ukqn`]p]oanre_aeonqjjejckj*

lner]pa?qopkianAjpepeaoajpepeao9jas?qopkianAjpepeao$jas

Qne$dppl6++hk_]hdkop6-034+=lnaoo*@]p]*Oanre_ao*?qopkianOanre_a*Dkop+

?qopkian@]p]Oanre_a*or_%%7

WKlan]pekj?kjpn]_pY

WSa^Cap$NaolkjoaBkni]p9Sa^Iaoo]caBkni]p*Fokj%Y

lq^he_?qopkianIkàhCap?qopkiano>uH]opJ]ia$opnejch]opj]ia%

w

++pdeooanre_aklan]pekjqoaoDPPLCAP]j`bkni]popdanaolkjoaejpkFOKJ

Heop8?qopkianIkàh:_qopkiano9jasHeop8?qopkianIkàh:$%7

eb$opnejc*EoJqhhKnAilpu$h]opj]ia%%

w

++napnearapda_khha_pekjkb_qopkiano_kilhapasepdCajàn]j`

++O]hqp]pekjnabanaj_alnklanpeaolklqh]pà]j`_]opejpk

++?qopkianIkàh`]p]_kjpn]_p*

_qopkiano9$bnki_ejajpepeao*?qopkiano*Atl]j`$Cajàn%

*Atl]j`$O]hqp]pekj%

sdana_*H]opJ]ia*?kjp]ejo$h]opj]ia%

oaha_pjas?qopkianIkàh

w

È9_*?qopkianÈ(

BenopJ]ia9_*BenopJ]ia(

H]opJ]ia9_*H]opJ]ia(

@]paKb>enpd9_*@]paKb>enpd(

C H A P T E R 5 N A S P . N E T A N D A J A X S O L U T I O N S

**191**

Cajàn9jasCajànIkàh

w

È9_*Cajàn*CajànÈ*PkOpnejc$%(

J]ia9_*Cajàn*CajànJ]ia

y(

O]hqp]pekj9jasO]hqp]pekjIkàh

w

È9_*O]hqp]pekj*O]hqp]pekjÈ(

@ao_nelpekj9_*O]hqp]pekj*O]hqp]pekj@ao_nelpekj

y

y%*PkHeop$%7

y

napqnj_qopkiano7

y

y

Listing 5-6 demonstrates how this bridge would be consumed in JavaScript.

**Listing 5-6.** *Consuming the Bridge Service from Within JavaScript* 8]ol6O_nelpI]j]cannqj]p9oanranE@9O_nelpI]j]can:

8Oanre_ao:

8]ol6Oanre_aNabanaj_aL]pd9z+Oanre_ao+>nèca*or_+:

8+Oanre_ao:

8+]ol6O_nelpI]j]can:

8èr:

***l]ca_kjpajpskqh`ckdana***

8+èr:

8o_nelppula9patp+f]r]o_nelp:

r]nlnktu7

r]nh]opj]ia9#Oiepd#7

bqj_pekjl]caHk]`$%

w

++pdao_nelpi]j]canoanre_anabanaj_a]qpki]pe_]hhucajan]pao]

++F]r]O_nelplnktupk_kjoqiapda>nècaoanre_a*

lnktu9jasiusa^oepa*_ki*oanre_ao*>nècaOanre_a$%7

lnktu*Cap?qopkiano>uH]opJ]ia$h]opj]ia(Kj?kilhapa(KjAnnkn%7

y

bqj_pekjKj?kilhapa$naoqhp%

w

++`k`]p]^ejèjcdana***

y

**192**

C H A P T E R 5 N A S P . N E T A N D A J A X S O L U T I O N S

bqj_pekjKjAnnkn$naoqhp%

w

++d]j`haannknodana****

y

8+o_nelp:

**Mixing ASP.NET Client and Server Models**

In reality, most web sites built using ASP.NET will want to mix both client and server models in order to get the benefits each model has to offer. For consuming your own data services from web pages, it is likely that the client- side model will be the weapon of choice, but you will still want to utilize the best features of ASP.NET server side to build parts of your web site.

Having a web site that contains some pages entirely using a server- centric model and some entirely using a client- centric model does not pose any real problems. However, mixing the client and server models on the same page is not as straightforward as it may first appear and should be approached with caution and planning. The reason that it is challenging is because ASP.NET server controls render their HTML ID attributes on the server, meaning that they are not known to the JavaScript developer at design time. Thus JavaScript that manipulates these rendered elements using the HTML DOM is not ensured to work, because the HTML

IDs may change as the page evolves, or because the elements are rendered from repeating data.

So long as no client- side JavaScript acts on HTML rendered server side, there is no problem in mixing these two models together. Additionally, ASP.NET does provide a mechanism to augment server- side markup with ASP.NET AJAX components, through the use of extender controls. To develop extender controls, you need to download the AJAX Control Toolkit from CodePlex at dppl6++sss*_kàlhat*_ki+=f]t?kjpnkhPkkhgep.

The AJAX control toolkit is an open source project led by Microsoft to develop rich AJAX

controls for ASP.NET AJAX. The project contains controls that are client- side AJAX controls and behaviors, complete with extenders so that you can attach the components to server- side controls. Additionally, the download includes a Visual Studio template so that you can create ASP.NET AJAX extenders for your own client- side components. It is worth looking at the toolkit for both its prebuilt, highly valuable controls and its extender functionality.

**Summary**

ASP.NET is an extremely broad and deep technology that cannot be comprehensively covered in a single chapter; the aim of this chapter is to provide enough knowledge of ASP.NET

to get you started in creating web sites that consume ADO.NET Data Services, so you can make informed decisions about whether to consume services using both the client and server model. To this extent, this chapter has described the following scenarios: s #ONSUMINGAPUBLICFACINGDATASERVICEUSING#CODERUNNINGONYOUR!30.%4WEB

site’s server

s #ONSUMINGYOUROWNPRIVATEDATASERVICEUSING*AVA3CRIPTCODERUNNINGONTHEBROWSER

s #ONSUMINGABRIDGESERVICEBYUSING*AVA3CRIPTCODERUNNINGONTHEBROWSERTOCALL

a bridge service, which in turn calls a public- facing data service from the web server using C#

C H A P T E R 5 N A S P . N E T A N D A J A X S O L U T I O N S

**193**

The key takeaway for this chapter is that you must consider the design of your web site in the context of the data services (or any other services) you plan to consume. If you are developing the data service, consider who the audience is, whether your web site is the only known consumer, and design the web site around these decisions. Think carefully how to best apply the strengths of both the client and server models to deliver an excellent user experience.

C H A P T E R 6

Mashing Up Data Services

**I**n Chapter 5, you created a solution using AJAX and ADO.NET Data Services. We outlined how we can use ADO.NET Data Services in ASP.NET solutions and introduced the AJAX add in for ADO.NET Data Services and provided a number of practical demonstrations of how to use this technology. In this chapter, we will focus on how we can a consume data services on the Web using a new concept called mashups. We will demonstrate, with a number of exercises, how to combine your data services using a new mashup editor from Microsoft called Popfly.

**Let’s Do the Mash**

According to Wikipedia the term “mashup” originally referred to the practice of mixing two or more songs together for use in genres such as hip hop and rap. In modern computing, the word has been applied to describe the process of creating new applications by combining or mashing together two or more preexisting application sources. These new mashup applications are used to create new and interesting services and products for consumers.

You can already find lots of different examples of mashups on the web, and new ones are appearing all the time. ProgrammableWeb is a web site dedicated to mashups, with over 3,450

listed at the time of this writing. An example of one of these mashups is BidNearBy, a neat mashup that combines eBay, Craiglist, and Amazon plus brand- name stores on a Google map so users can locate items near them (see Figure 6-1). Although this mashup is more complex behind the scenes than the example we’ll build in this chapter, it demonstrates multiple mashups on one web site.

**195**

![Image 38](index-200_1.jpg)

**196**

C H A P T E R 6 N M A S H I N G U P D A T A S E R V I C E S

**Figure 6-1.** *BidNearby: eBay, Google Maps, and Craigslist* Mashups have been around since the early years of the Internet but were difficult to create because of the business model used by players such as Yahoo and Microsoft: they required customers to sign up for services with a vendor- specific ID and providing those services in a vendor- specific portal. In this way, Yahoo and Microsoft would control customers’ data and lock them into using only their products and services. If users wanted to have the news from Microsoft and sports coverage from Yahoo, they would have to sign up with both vendors and log into each portal to view the information. This data- access model left no easy way for users to view all of their data in one place, let alone combine proprietary data from multiple sources.

Along with this restriction, vendors also published proprietary API interfaces for their services that were not web friendly and were built using C interfaces and dynamically linked libraries.

The old proprietary model fell by the wayside when Web 2.0 came along. Look at portals of today, such as Microsoft Live or iGoogle: they allow users data to be shared across multiple competing vendors, so you can now get news from Microsoft and sports from Yahoo in a single portal. With the Web 2.0 mind shift, companies started to recognize that the social networking aspects of the Internet could mean big money, and for them to excel in this new market, they must provide easy access to consumer data. Simply put, Web 2.0 web sites put consumers in charge of their data and enable them to easily share that data with friends and family.

“Consumer data” doesn’t necessary need to be sensitive information, such as social security numbers; the term refers to anything important to a customer, including family photos, local weather forecasts, or a query on a search engine for a product to buy. To enable easy access,

C H A P T E R 6 N M A S H I N G U P D A T A S E R V I C E S

**197**

vendors have started to change their proprietary interfaces to use open standards such as SOAP, XML- Remote Procedure Call (XML- RPC), and REST. In addition, data is also exposed by data feeds using RSS formats. ADO.NET Data Services fit perfectly into the mashup space, because they allow data to be easily shared by providing a RESTful uniform interface.

So how do we create a mashup? Mashup development follows a linear design process that can be summarized as follows:

**1.** Pick a subject.

**2.** Locate your data sources.

**3.** Sign up for the data vendors’ APIs.

**4.** Determine the intersections of the data.

**5.** Combine the data in a visual display.

**Sources of Mashups**

To determine the sources of a mashup, you must understand its purpose. The idea of a mashup may come from a business problem or your personal life experiences. For example, recently John was stranded overnight at a connecting airport, which meant he needed a hotel room.

A good mashup to solve this problem would be a web page that shows hotels close to the airport. The site could be enhanced by adding entertainment options in the area, because everyone gets bored looking at hotel walls.

The main sources of mashups can be categorized as mapping, photo, video, news, weather, search, and e- commerce. These sources can be provided by big and small vendors and are often listed on popular mashup web sites, such as ProgrammableWeb. These services usually require you to sign up for a developer’s API to prevent you from overusing the service and completely replicating the original web site. Some of the popular mashup sources are listed in Table 6-1.

**Table 6-1.** *Mashup Sources*

**Source**

**Category**

**Available at**

**APIs Used**

Microsoft Virtual Earth

Mapping

àr*hera*_ki+renpq]ha]npd

JavaScript interaction

Google Maps

Mapping

sss*ckkcha*_ki+]leo

JavaScript interaction

Yahoo Flickr

Photos

sss*bhe_gn*_ki+oanre_ao

REST, SOAP, and

XML- RPC

Microsoft Live Photos

Photos

àr*hera*_ki+ol]_ao_kjpnkh SOAP and REST

Google Picasa

Photos

sss*ckkcha*_ki+]leo

REST

Google Search

Search

_kà*ckkcha*_ki

SOAP and REST

Microsoft Live Search

Search

àr*hera*_ki+heraoa]n_d

SOAP

Yahoo Search

Search

àrahklan*u]dkk*_ki+oa]n_d REST

YouTube

Video

sss*ukqpq^a*_ki+àr

JavaScript interaction

eBay

E-commerce

àrahklan*a^]u*_ki

SOAP and REST

Microsoft Live Expo

E-commerce

àr*hera*_ki+atlk

SOAP and REST

Yahoo Shopping

E-commerce

àrahklan*u]dkk*_ki+

SOAP and REST

odkllejc

**198**

C H A P T E R 6 N M A S H I N G U P D A T A S E R V I C E S

**Intersecting Data**

Once you have identified your subject area and sources and signed up for all the vendors’ APIs, the next step is to determine the intersections of the data. Much like when you join or intersect two tables in a SQL JOIN statement, you are essentially trying to identify something in the output of one data source that can be used as input for the other. You can follow three simple steps to find these intersecting points:

**1.** List the input and output values from each source within your mashup.

**2.** Join them together by using one or more intersecting fields.

**3.** If the sources don’t quite fit together, another API or source must be used between the two original data sources (this step is optional).

Listing Input and Output Values

Suppose we wanted to create a mashup that showed nearby coffee shops on a map. To achieve this, we would probably use two sources, one that enabled us to search for coffee shops by location and another rendered these locations as pins on a map.

**Table 6-2.** *Source, Input, and Output Values for Our Coffee Shop Example*

 ****Mapping Display Source**

**Business Directory API Source**

API method

Oa]n_dBkn=``naoo>uVel?kà=j`>qoejaooPula$%

=``Lej$%

Input(s)

ZipCode, ‘Coffee Shop’

Latitude, Longitude,

PinDescription

Output(s)

Description, BusinessName, AddressLine1,

‘Visual Display Only’

AddressLine2, City, ZipCode

Joining Sources

If we consider the intersections of the data in Table 6-2, we basically want to take the BusinessName (coffee shop name) field and show this in conjunction with the pins on the map. Here, we have a problem because we only have the address details of the coffee shop, not the latitude and longitude points that the mapping display requires. We’ll need to follow the last step.

Adding Additional Sources Until the Mashup Details Fit Together The final step is to add another source to the mashup that can be used to convert the addressing details that are output from the Oa]n_dBkn=``naoo>uVel?kà=j`>qoejaooPula$% method into latitude and longitude points by a process called geocoding. To do this, we need a new source that calls a worldwide geocode service, which accepts an address and converts it to latitude and longitude points. This new source would fit between the two other sources to provide these points to the =``Lej$% method.

**Mashup Environments**

Most mashup environments are What You See Is What You Get (WYSIWYG) visual interfaces that are used to graphically build mashups. Often, they allow you to drag and drop the different

![Image 39](index-203_1.jpg)

C H A P T E R 6 N M A S H I N G U P D A T A S E R V I C E S

**199**

sources of a mashup onto a design surface where you can connect them together using either code or basic input fields. Some environments have built- in social networking aspects, which allow users to share their creations with others using popular social networking applications such as Facebook. The vendors of these environments vary from start- ups to big players such as Google, Microsoft, and Yahoo. We’ll briefly describe four popular mashup environments, and later in the chapter, we’ll dive deeper into Microsoft Popfly and explain how to use it with ADO.NET Data Services.

Google Mashup Editor

Google Mashup Editor (see Figure 6-2) is an online tool that uses tags that compile into AJAX

UI components. Users can combine data from RSS feeds with Google services such as Google Base and Google Maps. As at time of this writing, there is limited access to the beta release of the Google Mashup Editor. A screen shot of the Google Mashup Editor is shown in Figure 6-2.

s *Features*

*s* IntelliSense online text editor

*s* Google HTML tags, such as ci6`]p], ci6heop, and ci6epai, are used to provide access to Google services and outside data feeds

*s* Ability to publish mashups as Google applications *s* Ability to create Google gadgets that can be shared with other users s *Data services support*: *REST JSON support via JavaScript **Figure 6-2.** *Google Mashup Editor**

 *![Image 40](index-204_1.jpg)

**200**

C H A P T E R 6 N M A S H I N G U P D A T A S E R V I C E S

Microsoft Popfly

Popfly, Microsoft’s contribution to the mashup space, is built around social networking concepts, so mashups can be created and shared by users (see Figure 6-3). Popfly blocks contain a JavaScript code library that is used to retrieve data from an endpoint, and the online tool allows you to connect similar blocks together. Popfly also includes a basic web page editor that can be used to embed mashups.

s *Features*

*s* Online community

*s* Sliverlight online mashup editor

*s* Ability to create and rate other users’ blocks *s* Ability to create and share web pages

*s* Search for other users blocks and mashups

*s* JavaScript-based scripting language

s *Data services support*: REST JSON support in blocks via JavaScript **Figure 6-3.** *Popfly mashup editor*

![Image 41](index-205_1.jpg)

C H A P T E R 6 N M A S H I N G U P D A T A S E R V I C E S

**201**

N**Tip** Apress has published a book by Microsoft employee Eric Griffin called *Foundations of Popfly* (2008) that describes Microsoft Popfly in detail.

Yahoo Pipes

Yahoo Pipes (see Figure 6-4) is a powerful visual composition tool that allows aggregation and manipulation of Web content. The basic concepts are similar to Popfly: you can connect pipes (like Popfly blocks) that link to underlying data sources to create mashup output. Pipe’s doesn’t allow you to view the source code of the prebuilt pipes like Popfly does. However, the environment has an advantage of providing relevant programming type methods that allow counting, sorting, and filtering of data (these methods are available in Popfly, but the feature is nicer in Pipes). The Pipes visual tool gives a really clear view of the processing is taking place without requiring you to drill down into the pipe.

s *Features*

*s* Visual online tool used to connect pipes together *s* Prebuilt modules for importing data, user input, and operators *s* Ability to publish mashups as Yahoo widgets

s *Data services support*: *REST JSON support **Figure 6-4.** *Yahoo Pipes**

 ***202**

C H A P T E R 6 N M A S H I N G U P D A T A S E R V I C E S

**Using Microsoft Popfly**

Microsoft Popfly was introduced in May 2007 as a mashup editor aimed at nonprogrammers.

Popfly, which uses Web 2.0 social networking concepts, encourages users to share mashups with their friends via Microsoft’s online community where users can view blocks, code, and web pages that have been created by others. Community members can also rate one another’s efforts.

Popfly services center around Windows Live, so to access Popfly, you need a Windows Live ID. So before you start you must register your e-mail address with Windows Live. After creating an ID or using an existing ID, you can simply log in by clicking the Sign In button on the Popfly home page (dppl6++sss*lklbhu*_ki). The online Popfly environment is created in Silverlight, a free tool from Microsoft, so you’ll need to install a version of this before you can use Popfly. We recommend the most recent version, Sliverlight 2.0 at the time of this writing.

To install Sliverlight, navigate to dppl6++oehranhecdp*jap+, and click the Getting Started link to install Sliverlight 2 for Windows.

The key features of the Popfly environment are as follows:

*s* Blocks

*s* Mashup design surface

*s* Web page creation

*s* Mashup sharing

*s* Block development capabilities

**Blocks**

Creating mashups in Popfly is simple. You are not required to understand the underlying APIs associated with the sources of the mashups, because Popfly encapsulates these sources into visual blocks; in other words, Popfly wraps up vendors’ APIs or services so that they can be used in your mashup. Some blocks are generic such as the RSS feed block, which can be used to get RSS data from any web site, shown in Figure 6-5\. Also, specific blocks can be created for services, such as an RSS feed from Yahoo news.

To create a mashup, you simply select the blocks that are associated with the mashup and drag these onto the visual design surface. Once the blocks are on the design surface, you can then configure them and link them together to achieve the desired output. The Popfly environment contains a ready- made collection of blocks from well- known sources such as Virtual Earth, Flickr, and Facebook. For easy access, blocks are stored in categories such as mapping, images and video, and local community. Although you’ll find many different categories blocks, they basically fall into two types: display and data. A mashup can contain as many data blocks as required, but only one display block can be used on the design surface at any one time.

Each block has input and output points, shown to you as circles, and these are used as simple connection points to other blocks. On the left- hand side of the block is the input, and on the right- hand side is the output. A block can have multiple inputs but only one output. To remove a block, click the “X” icon. To configure it, click the wrench, and for help, click the light bulb. You can see these icons in Figure 6-5.

![Image 42](index-207_1.jpg)

![Image 43](index-207_2.jpg)

C H A P T E R 6 N M A S H I N G U P D A T A S E R V I C E S

**203**

**Figure 6-5.** *RSS Feed block*

After you click the wrench icon to configure a block, after a brief zoom animation a screen appears that shows a list of operations on the surface of the block. Blocks have two modes of configuration: simple, shown in Figure 6-6, or advanced, shown in Figure 6-7\. By default, the simple mode is used, so you can simply choose an operation from a drop- down menu and specify the inputs.

**Figure 6-6.** *Popfly’s simple block configuration mode*

![Image 44](index-208_1.jpg)

**204**

C H A P T E R 6 N M A S H I N G U P D A T A S E R V I C E S

**Figure 6-7.** *Popfly’s advanced block configuration mode* Similar to other Microsoft development concepts, a block’s architecture contains two components: an XML description file and a code- behind file. The XML file describes the block’s properties and operations, which will appear on the mashup creator surface in configuration mode. The code- behind file contains JavaScript that executes the defined operations. The description and code files together create a functional block.

**Mashup Design Surface**

The mashup design surface (shown in Figure 6-3) is an interactive online tool where blocks can be linked together. It allows developers to design mashups without having to write a single line of code. Connecting data services to blocks is just a case of drawing a line between them.

On the interface’s left side, the blocks are categorized (Display, Images & Video, Maps, News

& RSS, Shops, and so on). The design surface allows you to search for by name using the search textbox.

**Web Page Creation**

Popfly comes with a WYSIWYG web page editor that you can use to create web pages containing shared mashups. You can access the web page creator by clicking Main Menu ¢ Create Stuff ¢

Web Page. The editor, which works similar to SharePoint Designer, allows you to configure the

C H A P T E R 6 N M A S H I N G U P D A T A S E R V I C E S

**205**

look of your mashup on a web page and includes HTML editor features that give you the ability to create hyperlinks, embed images, and change page styles.

After creating these web pages, you can share them with the Popfly community or externally on the Internet using the Popfly community’s built- in hosting features.

**Sharing Mashups**

Popfly is all about being nice and sharing with your friends. Once you have created your blocks or web pages, you can share them with others. In turn, you can see how other users have developed their code. Additionally, if you like the functionality of the code but want it to be extended slightly, you can simply create a new version by copying, or *ripping*, the original code.

The option to share the mashup is specified in the My Stuff ¢ Projects section of Popfly and is achieved clicking the MashOut option. The options for sharing your mashup are as follows: s *Embed the mashup*: The mashup can be used in any HTML page, including the web page creation tool provided with the Popfly Environment. The HTML that is automatically generated is similar to the code generated on a YouTube link; here’s an example.

8ebn]iaopuha9#sèpd61,,lt7daecdp6/31lt7

#on_9#dppl6++sss*Lklbhu*_ki+qoano+fka^hkco£

+Naop]qn]jpN]pejcI]odql*oi]hh#

bn]ia^knàn9#jk#]hhkspn]jol]naj_u9#pnqa#:

8+ebn]ia:

s *Download as a Windows Vista Gadget:* Popfly creates an installation package that can be used to install the mashup as a gadget. However, on the default visual desktop size of the gadget, this means that the mashup potentially won’t fit into the gadget, and you will need to scroll up and down.

s *Windows Live spaces*: You can add the mashup to your pages within your Windows Live spaces.

s *Share on Facebook, Diggit, Reddit*: This option allows the mashup to appear as an application on multiple social networking web sites.

s *E-mail the mashup*: E-mail a link to the new mashup using your registered Windows Live e-mail account. This link can then be used to navigate to the shared mashup with a browser.

In addition to these sharing options, the Popfly team is currently working on support for hosting Window Forms and Windows Presentation Foundation applications.

N**Tip** Sharing other users’ code can cause issues when the underlying block is changed. Currently, the only way to keep in control of your mashup is to create all the blocks yourself. If you like the functionality of other users’ blocks, its best to create your own version of ripped blocks.

**206**

C H A P T E R 6 N M A S H I N G U P D A T A S E R V I C E S

**Block Development**

If there isn’t a block available that matches your mashup requirement, you can create your own block using the online block creation tool or Visual Studio. Recall that a block consists of two components: an XML file and a JavaScript file. The XML file is the definition of the operations, input, and output, while the JavaScript file contains the implementation. The online block creation tool is hosted on the Popfly web site and displays these files in two large text boxes with no IntelliSense feature. This tool doesn’t provide a good development experience, so we recommended only using online block creation for simple tweaking to blocks.

Use Visual Studio for any significant block development. Let’s compare the two ways of creating a block. We’ll start by creating a block that simply outputs “Hello World” in Exercise 6- 1.

**EXERCISE 6- 1: CREATING A HELLO WORLD BLOCK**

This exercise will walk you through how to create a Hello World block using the online block creation tool and Visual Studio 2008.

**Sign Up for Popfly**

The first step is to create a Popfly account by signing in with your Windows Live account.

**1.**

Navigate to dppl6++sss*Lklbhu*_ki.

**2.**

Click Sign In.

**3.**

Accept the terms and conditions, and click OK.

**Create the Hello World Block Using the Online Tool**

**1.**

On the Popfly web site, navigate to Create ¢ Block. The screen shown in Figure 6-8 will appear.

**2.**

By default, a sample Hello World block is shown. To run this block, click the Save & Run icon in the top right- hand corner of the screen. This will show a dialog block that asks for the project’s name, description, and tags. Name the project Hello World Basic, and leave all the other fields blank. Click OK.

**3.**

Allow the web site to display pop- ups, and click the Save & Run icon to launch another browser displaying the block as part of an example mashup. Click Run, which has the play- button image. This will display

“Hello, world!”

![Image 45](index-211_1.jpg)

C H A P T E R 6 N M A S H I N G U P D A T A S E R V I C E S

**207**

**Figure 6-8.** *The online block creation tool*

**Create the Hello World Block Using Visual Studio 2008**

**1.**

Download the Visual Studio Popfly Explorer by navigating to dppl6++sss*Lklbhu*_ki, clicking Create Stuff ¢ Popfly Explorer, and clicking Download Popfly Explorer.

**2.**

Install the Popfly Explorer by double- clicking the Popfly MSI installer. Leave the default options.

**3.**

To confirm that Popfly has been successfully installed, open Visual Studio 2008, and make sure a new Popfly menu appears.

**4.**

Create a new Popfly block by selecting File ¢ New ¢ Web Site. Select Popfly Block, and specify the project location, type **DataServicesHelloWorld** for the name, and click OK. Choose Basic Block from the options presented, and click Finish again.

 ****The files that are created are àb]qhp*fo and àb]qhp*tih. These files contain a default implementation of a Hello World block.**

 ****5.**

Now that we have created the block, let’s test it by uploading it to our Popfly space. First sign in to Popfly using the Popfly Explorer in the Visual Studio Solution Explorer, as shown in Figure 6-9\. If the Popfly Explorer doesn’t appear, click the Popfly menu, and select Show Popfly Explorer.

![Image 46](index-212_1.jpg)

**208**

C H A P T E R 6 N M A S H I N G U P D A T A S E R V I C E S

**Figure 6-9.** *Signing in from Popfly Explorer*

**6.**

To publish the block to the Popfly environment using Visual Studio, click the Popfly menu, and choose Save Project to Popfly. When the Popfly project dialog appears, type **DataServicesHelloWorld** as the name of the data block. Next, click Accept and Publish and then Ok. If prompted, choose Open Local Copy.

**7.**

Run the block in Visual Studio by pressing F5, and the Popfly environment will appear in a browser. Click the green Run icon to start the mashup, and click the Debug Console icon to see information messages.

N**Tip** You can create only a single block within a Visual Studio project. If multiple blocks are required, create each block in its own web site project.

Because the block XML and the JavaScript files are the key components of Popfly blocks, understanding them well is essential, so we will now describe these in greater detail.

**XML Definition Files**

Blocks’ XML definition files store metadata associated with the JavaScript and are used by the online tool. Their purposes are to describe the block, in terms of the inputs and outputs, and provide description tags that can be used to locate the block. The metadata definition stored in the >hk_g@abejepekj*tò file determines how the XML is structured and validates the

C H A P T E R 6 N M A S H I N G U P D A T A S E R V I C E S

**209**

XML. If you would like to view this definition, navigate to dppl6++sss*lklbhu*_ki+o_dai]o+

^hk_go_dai]*tò. To explain the key parts of the XSD file, let’s first walk through the structure of the XML file for the Hello World block. We will change the block to accept two input parameters and output a custom object.

The top element contains a 8^hk_g: node, which has a class attribute pointing to the JavaScript class definition associated with the block. We will change the class name from DahhkSknh`?h]oo to =lnaooDahhkSknh`?h]oo as follows:

8^hk_g_h]oo9=lnaooDahhkSknh`?h]oo:

The next important part is the collection of operations that define the service. These are contained within a parent 8klan]pekjo: node, and at least one operation is required by the designer. Each operation defined should map to the methods within the JavaScript class. Each operation’s 8klan]pekj: node contains the name of the JavaScript function and a human- friendly description used by the Popfly online designer. We will leave the operation as dahhk. The _]hhIkà attribute is by the Popfly API to understand how the method is called, and it can take one of three values: ]qpk, ]ouj_, or ouj_.

8klan]pekjo:

8klan]pekjj]ia9dahhk_]hhIkà9]qpk:

8ào_nelpekj:O]uDahhk*8+ào_nelpekj:

The input and output of the operation need to be defined next. The input parameters are contained within an 8ejlqpo: parent node. Each input needs to match the parameter of the JavaScript function contained in the j]ia attribute of the operation. We will modify the dahhk operator to accept two input parameters: a first name and a last name. When specifying an input node, additional attributes can be set to establish whether the parameter is required and its type. In addition, the input node can contain three values: a description, a default value, and constraints. The description is used by the designer, and the default value should be specified when the namqenaàttribute is set to pnqa. The constraints node is used to validate user input, such as setting a range of values or allowing only certain values (e.g., from an option group). We will constrain the block to only allow names of the Beatles. The inputs for the block follow:

8ejlqpj]ia9BenopJ]ianamqenà9pnqapula9opnejc:

8ào_nelpekj:BenopJ]ia8+ào_nelpekj:

8àb]qhpR]hqa:Fkdj8+àb]qhpR]hqa:

8_kjopn]ejpo:

8_kjopn]ejpi]j`]pknu9pnqapula9kjaKb:

8r]hqa:Fkdj8+r]hqa:

8r]hqa:L]qh8+r]hqa:

8r]hqa:Nejck8+r]hqa:

8r]hqa:Caknca8+r]hqa:

8+_kjopn]ejp:

8+_kjopn]ejpo:

8+ejlqp:

8ejlqpj]ia9H]opJ]ianamqenà9pnqapula9opnejc:

8ào_nelpekj:H]opJ]ia8+ào_nelpekj:

8àb]qhpR]hqa:Hajjkj8+àb]qhpR]hqa:

**210**

C H A P T E R 6 N M A S H I N G U P D A T A S E R V I C E S

8_kjopn]ejpo:

8_kjopn]ejpi]j`]pknu9pnqapula9kjaKb:

8r]hqa:Hajjkj8+r]hqa:

8r]hqa:I_?]npju8+r]hqa:

8r]hqa:Op]nn8+r]hqa:

8r]hqa:D]nneokj8+r]hqa:

8+_kjopn]ejp:

8+_kjopn]ejpo:

8+ejlqp:

You can output data from blocks in two ways: as an object definition or an array of objects or as HTML. The hello world block presently outputs “Hello world!” as HTML. Instead of using HTML, we will change this output to use an object definition, which is helpful because objects have properties that can be set by other connected blocks in mashups. Output parameters are contained within an 8kqplqpo: parent node. The output parameter that we will specify is a DahhkSknh`K^fa_p:

8kqplqpo:

8kqplqpeo=nn]u9b]hoapula9DahhkSknh`K^fa_p+:

8+kqplqpo:

N**Tip** You should always try to return objects from blocks.

The final part of the definition is to specify one or more objects that can be used in the block. Each object requires a JavaScript class definition created in the code file: 8k^fa_po:

8k^fa_pj]ia9DahhkSknh`K^fa_p:

8beah`j]ia9BenopJ]iapula9opnejceo=nn]u9b]hoa+:

8beah`j]ia9H]opJ]iapula9opnejceo=nn]u9b]hoa+:

8+k^fa_p:

8+k^fa_po:

The block’s XML file is ultimately linked to the functions that are exposed by the service.

The block’s final XML code is shown in Listing 6-1.

**Listing 6-1.** *The Hello World Block’s Updated XML*

8;tihranoekj9-*,;:

8))Pdeoeo]o]ilha^hk_gào_nelpekj*?d]jcaepbknukqn^hk_g*)):

8^hk_gtihjo6toe9dppl6++sss*s/*knc+.,,-+TIHO_dai])ejop]j_a toe6jkJ]iaol]_aO_dai]Hk_]pekj9dppl6++sss*lklbhu*_ki+o_dai]o+^hk_go_dai]*tò _h]oo9=lnaooDahhkSknh`?h]oo:

8klan]pekjo:

8klan]pekjj]ia9dahhk:

C H A P T E R 6 N M A S H I N G U P D A T A S E R V I C E S

**211**

8ào_nelpekj:O]udahhk*8+ào_nelpekj:

8ejlqpo:

8ejlqpj]ia9BenopJ]ianamqenà9pnqapula9opnejc:

8ào_nelpekj:BenopJ]ia8+ào_nelpekj:

8àb]qhpR]hqa:Fkdj8+àb]qhpR]hqa:

8_kjopn]ejpo:

8_kjopn]ejpi]j`]pknu9pnqapula9kjaKb:

8r]hqa:Fkdj8+r]hqa:

8r]hqa:L]qh8+r]hqa:

8r]hqa:Nejck8+r]hqa:

8r]hqa:Caknca8+r]hqa:

8+_kjopn]ejp:

8+_kjopn]ejpo:

8+ejlqp:

8ejlqpj]ia9H]opJ]ianamqenà9pnqapula9opnejc:

8ào_nelpekj:H]opJ]ia8+ào_nelpekj:

8àb]qhpR]hqa:Hajjkj8+àb]qhpR]hqa:

8_kjopn]ejpo:

8_kjopn]ejpi]j`]pknu9pnqapula9kjaKb:

8r]hqa:Hajjkj8+r]hqa:

8r]hqa:I__]npu8+r]hqa:

8r]hqa:Op]nn8+r]hqa:

8r]hqa:D]nneokj8+r]hqa:

8+_kjopn]ejp:

8+_kjopn]ejpo:

8+ejlqp:

8+ejlqpo:

8kqplqpo:

8kqplqpeo=nn]u9b]hoapula9DahhkSknh`K^fa_p+:

8+kqplqpo:

8+klan]pekj:

8k^fa_po:

8k^fa_pj]ia9DahhkSknh`K^fa_p:

8beah`j]ia9BenopJ]iapula9opnejceo=nn]u9b]hoa+:

8beah`j]ia9H]opJ]iapula9opnejceo=nn]u9b]hoa+:

8+k^fa_p:

8+k^fa_po:

8+klan]pekjo:

8+^hk_g:

**JavaScript Class Definition**

JavaScript is a dynamic, weakly typed, prototype- based language. Each object that is defined can have properties and methods dynamically assigned to it. The language has no concept of classes; instead, prototype functions are used to define properties, methods, and inheritance. In class- based programming, such as in .NET C#, the structure of the class is defined

**212**

C H A P T E R 6 N M A S H I N G U P D A T A S E R V I C E S

statically. When the class is instantiated, the language uses the structure of the class to hold the instance data. However, in prototype programming, objects are cloned from prototype functions, instead of the class definitions being static properties, and methods can be dynamically assigned to the object at runtime. Prototype functions are used extensively in the AJAX

toolkit to help with the development experience with JavaScript and its ability to simulate object- orientated capabilities.

N**Tip** We recommend further background reading on JavaScript and Prototype functions using books such as *Pro JavaScript Techniques* by John Resig (Apress, 2006).

In Popfly, JavaScript prototype functions are used to define objects that are used by the interface. Let’s now define the functions that will implement our block’s XML interface. The first part of the block’s JavaScript file contains references to two JavaScript assemblies. These assemblies are not required for the online tool but are needed in Visual Studio to provide IntelliSense. Here are those references:

+++8nabanaj_aj]ia9Ie_nkokbp=f]t*fo]ooai^hu9Ouopai*Sa^*Atpajoekjo(

Ranoekj9/*1*,*,(?qhpqna9jaqpn]h(Lq^he_GauPkgaj9/->B/412=@/20A/1+:

+++8nabanaj_aj]ia9Ie_nkokbp*Lklbhu*Atlhknan*Sev]n`*>hk_g=LE*fo

]ooai^hu9Ie_nkokbp*Lklbhu*Atlhknan*Sev]n`(Ranoekj9-*,*,*,(?qhpqna9jaqpn]h(£

Lq^he_GauPkgaj9_-_a^1/^.-3b.04,+:

The next part of the JavaScript code is a default constructor for the class definition: bqj_pekj=lnaooDahhkSknh`?h]oo$%

w

y

If the class requires initialization of variables, these can be specified as a prototype function in the ejepe]heva function of the =lnaooDahhkSknh`?h]oo. Popfly will call this function if the d]oEjepe]heva attribute is set to pnqa on the >hk_g node (8>hk_g_h]oo9

=lnaooDahhkSknh`?h]ood]oEjepe]heva9pnqa:). The class function follows:

=lnaooDahhkSknh`?h]oo*lnkpkpula*ejepe]heva9bqj_pekj$%w

y

Each operation that needs to be exposed by the JavaScript class is defined as a prototype function. In the Hello World block definition, we modify the dahhk operations to pass two parameters and return a custom DahhkSknh`K^fa_p:

=lnaooDahhkSknh`?h]oo*lnkpkpula*dahhk9bqj_pekj$benopJ]ia(h]opJ]ia%w r]ndahhkSknh`Naoqhp9jasDahhkSknh`K^fa_p$benopJ]ia(h]opJ]ia%7

napqnjdahhkSknh`Naoqhp7

y7

C H A P T E R 6 N M A S H I N G U P D A T A S E R V I C E S

**213**

We must now define the objects as another function definition. Note that this doesn’t need to be a prototype function, because shared instances aren’t required.

bqj_pekjDahhkSknh`K^fa_p$benopJ]ia(h]opJ]ia%

w

pdeo*BenopJ]ia9benopJ]ia7

pdeo*H]opJ]ia9h]opJ]ia7

y

Finally, we would like the DahhkSknh`K^fa_p to implement a pkOpnejc$% method so that it will display a formatted string when it is output into the environment. The string can be output as HTML.

DahhkSknh`K^fa_p*lnkpkpula*pkOpnejc9bqj_pekj$%w

r]ndpih98èr:7

dpih'98opnkjc:Iub]rknepa>a]phaeo'pdeo*BenopJ]ia''pdeo*H]opJ]ia

'8+opnkjc:

dpih'98+èr:7

napqnjdpih7

y7

The final JavaScript code is shown in Listing 6-2.

**Listing 6-2.** *Hello World Updated Block JavaScript file* 8;tihranoekj

++Pdeoeookiao]ilhaF]r]O_nelp_kà*?d]jcaepbknukqn^hk_g*

bqj_pekj=lnaooDahhkSknh`?h]oo$%

w

y

=lnaooDahhkSknh`?h]oo*lnkpkpula*dahhk9bqj_pekj$benopJ]ia(h]opJ]ia%w r]ndahhkSknh`Naoqhp9jasDahhkSknh`K^fa_p$benopJ]ia(h]opJ]ia%7

napqnjdahhkSknh`Naoqhp7

y7

DahhkSknh`K^fa_p*lnkpkpula*pkOpnejc9bqj_pekj$%w

r]ndpih98èr:7

dpih'98opnkjc:Iub]rknepa>a]phaeo'pdeo*BenopJ]ia''pdeo*H]opJ]ia

'8+opnkjc:

dpih'98+èr:7

napqnjdpih7

y7

bqj_pekjDahhkSknh`K^fa_p$benopJ]ia(h]opJ]ia%

w

pdeo*BenopJ]ia9benopJ]ia7

pdeo*H]opJ]ia9h]opJ]ia7

y

**214**

C H A P T E R 6 N M A S H I N G U P D A T A S E R V I C E S

If you would like to try the new updated block XML and JavaScript, open the Hello World block from Popfly by selecting Create ¢ Block. Locate the DataServicesHelloWorld block.

Open the Block Description, and overwrite it with the XML file shown in Listing 6-1\. Overwrite the block’s code using Listing 6-2\. After that, click the Save & Run icon to run the new block.

A new browser window will load; click the Run icon to see the output, which should be “My favorite Beatle is John Lennon”. Click the wrench icon on the block to change the first name and last name properties.

**Handling Errors**

Exception handling in Popfly blocks should generally be avoided, because if an exception is thrown, all mashup processing will stop. For example, if we are processing a collection of objects and stop on the first one, no other objects would be displayed. If errors need to be shown to end users, these should be returned as strings in the display using the ajrenkjiajp*

kqplqp$8patp:% function. Pop- up alerting using the JavaScript ]hanp$% function should be avoided, because using this takes the current focus from the browser.

**Developing Popfly Blocks with Data Services**

There are two categories of Popfly blocks: display and API. The display block is used to visually display something to users. The API Popfly block is used encapsulate calls to web services and APIs, which are then exposed externally as Popfly operations. In this respect, any data services that are called are treated like any other API. Only one consideration must be made for data services. Because they are often hosted on a different domain, you must use cross- domain call for these services. Cross- domain calls, logically at least, are those that interact with a service outside the current server domain, for example, to retrieve Yahoo data from a server inside the Amazon domain.

Here’s why this is important when developing Popfly blocks: by default, the browser security will either prompt the user for permission to make the cross- domain call or throw an error with no prompting. To prevent this situation, the Popfly environment contains a number of helpers to retrieve data from data services and other HTTP sources. These methods are capPatp$%, capTih$%, and capDpplNaolkjoa$% and are explained in detail in the following sections.

**Data Retrieval Methods**

The key parameters of the data retrieval methods are the URL and headers. The URL defines which data service to call, and the headers specify one or more HTTP headers to pass into the call. This provides the ability to return the data in a JSON format by specifying the application or JSON MIME type in the HTTP =__alp header.

getText() Methods

These methods perform an HTTP GET that retrieves an HTML or XML HTTP response from the URL given. The ]ouj_ method uses a callback function that is invoked once the data has been fetched, and is similar to an AJAX callback function. Here are the methods:

C H A P T E R 6 N M A S H I N G U P D A T A S E R V I C E S

**215**

s patp9ajrenkjiajp*capPatp$8qnh:%

s patp9ajrenkjiajp*capPatp$8qnh:(8_]hh^]_g:%

getXml() Methods

These methods retrieve the HTTP response and parse it into an XML document. HTTP headers can be passed into the request by creating these to a JavaScript variable first: s r]nda]àno9WjasDa]àn$gau(r]hqa%(jasDa]àn$_kjpajp)pula(patp+

tih%Y7

s dpplNaolkjoa9ajrenkjiajp*CapTih$dppl6++okiaqnh(jqhh(da]àno%7

The 8gau: parameter is used for blocks that have developer keys. The 8`]p]: parameter is used when performing a HTTP POST operation.

Here are the methods:

s 8tihk^fa_p:9ajrenkjiajp*capTih$8qnh:(8gau:(8da]àno:(8`]p]:%

s 8tihk^fa_p:9ajrenkjiajp*capTih=ouj_$8qnh:(8gau:(8da]àno:(8`]p]:(

8_]hh^]_g:%

getHttpResponse() Methods

These methods are similar to capTih except that you can specify a return type to load the response into:

s 8tihk^fa_p:9ajrenkjiajp*capDpplNaolkjoa$8qnh:(8gau:(8da]àno:(8`]p]:(

8napqnjPula:%

s 8tihk^fa_p:9ajrenkjiajp*capDpplNaolkjoa=ouj_$8qnh:(8gau:(8da]àno:(

8`]p]:(8_]hh^]_g:(8napqnjPula:%

**Creating a Data Services Block**

To help you understand how to create Popfly blocks, let’s walk through an Exercise 6- 2, which shows how we would expose the Northwind data service we created in Chapter 2\. To do this, we must host the Northwind service on a public- facing server. For the purpose of this demonstration, we have hosted the Northwind service on dppl6++`]p]oanre_ao*oldanacaj*_ki+

Jknpdsej`+Jknpdsej`*or_.

**EXERCISE 6- 2: CREATING A DATA SERVICES BLOCK**

This exercise will walk you through how to create a Hello World block using the online block creation tool and Visual Studio 2008.

**1.**

First, we must create a Visual Studio solution to host the data block. Let’s create a Visual Studio 2008 Popfly block project: In Visual Studio, select File ¢ New ¢ Web Site, and select Popfly Block. Specify the project location, and type **DataServicesNorthwind** for **the name. Click OK, and choose Basic Block from the options presented. Click Finish.**

 ****216**

C H A P T E R 6 N M A S H I N G U P D A T A S E R V I C E S

**2.**

Now, we must create the XML metadata associated with the service. This data block will expose a single method, capJknpdsej`?qopkiano$%. This method will accept a ?epu argument and output a collection of ?qopkian objects. The input parameter that is specified will contain a default value of Hkj`kj. The àb]qhp*til file in the new DataServicesNorthwind project should be overwritten with Listing 6-3.

**Listing 6-3.** *Northwind XML Definition*

8;tihranoekj9-*,;:

8^hk_gtihjo6toe9dppl6++sss*s/*knc+.,,-+TIHO_dai])ejop]j_a toe6jkJ]iaol]_aO_dai]Hk_]pekj9dppl6++sss*lklbhu*_ki+o_dai]o+

^hk_go_dai]*tò

_h]oo9Jknpdsej`?h]oo:

8klan]pekjo:

8klan]pekjj]ia9capJknpdsej`?qopkiano>u?epu_]hhIkà9]qpk: 8ào_nelpekj:NapnearaoJknpdsej`?qopkiano>u?epu8+ào_nelpekj: 8ejlqpo:

8ejlqpj]ia9?epuJ]ianamqenà9pnqapula9opnejc:

8ào_nelpekj:?epuJ]ia8+ào_nelpekj:

8àb]qhpR]hqa:Hkj`kj8+àb]qhpR]hqa:

8+ejlqp:

8+ejlqpo:

8kqplqpo:

8kqplqpeo=nn]u9pnqapula9_qopkik^fa_p9?qopkian+:

8+kqplqpo:

8+klan]pekj:

8+klan]pekjo:

8k^fa_po:

8k^fa_pj]ia9?qopkian:

8beah`j]ia9?qopkianE@pula9opnejceo=nn]u9b]hoa+:

8beah`j]ia9?kil]juJ]iapula9opnejceo=nn]u9b]hoa+:

8+k^fa_p:

8+k^fa_po:

8+^hk_g:

**3.**

The next step in the process is to add the JavaScript definition that acts against the XML definition. The methods must be written as JavaScript object functions that are defined as prototypes. The JavaScript class name must match the 8^hk_g_h]oo9Jknpdsej`?h]oo: attribute that was specified in the XML definition file, and the public prototype methods must match the XML definition’s operations. Thus, we need to have a single prototype function called capJknpdsej`?qopkiano$% that contains a ?epu string argument.

Using the code in Listing 6-4, overwrite everything in the àb]qhp*fo *file in the project except the references to the Microsoft AJAX and Popfly Explorer assemblies—you must not remove those.*

 ***Listing 6-4.** *Northwind JavaScript Definition*

+++8nabanaj_aj]ia9Ie_nkokbp=f]t*fo]ooai^hu9Ouopai*Sa^*Atpajoekjo(£

toeRanoekj9/*1*,*,(?qhpqna9jaqpn]h(Lq^he_GauPkgaj9/->B/412=@/20A/1+:

+++8nabanaj_aj]ia9Ie_nkokbp*Lklbhu*Atlhknan*Sev]n`*>hk_g=LE*fo£

toe]ooai^hu9Ie_nkokbp*Lklbhu*Atlhknan*Sev]n`(Ranoekj9-*,*,*,(£

C H A P T E R 6 N M A S H I N G U P D A T A S E R V I C E S

**217**

?qhpqna9jaqpn]h(Lq^he_GauPkgaj9_-_a^1/^.-3b.04,+:

+++))))))))))))))))))))))))))))))))))))))))))))))))))))))))))))))))

++à_h]na+àbejapda_h]oo

bqj_pekjJknpdsej`?h]oo$%w

y

++àbejapdacap?qopkianobqj_pekjejpda_h]oo

Jknpdsej`?h]oo*lnkpkpula*capJknpdsej`?qopkiano>u?epu9bqj_pekj$?epuJ]ia%

w

r]nfokjPatp9ajrenkjiajp*capDpplNaolkjoa$£

dppl6++`]p]oanre_ao*oldanacaj*_ki+Jknpdsej`+Jknpdsej`*or_+£

?qopkiano; behpan9$?epuam#'?epuJ]ia'#%£

(jqhh(WwGau6=__alp(R]hqa6]llhe_]pekj+fokjyY(jqhh%7

r]nnaolkjoa9$ar]h$$'fokjPatp*naolkjoaPatp'%%%*`7

r]nnaoqhpo9WY

r]n_qnnajpNaoqhp9wy

bkn$r]neejnaolkjoa%

w

_qnnajpNaoqhp9jas?qopkian$naolkjoaWeYW?qopkianE@Y(

naolkjoaWeYW?kil]juJ]iaY%7

naoqhpo*lqod$_qnnajpNaoqhp%7

y

napqnjnaoqhpo7

y

?qopkian*lnkpkpula*pkOpnejc9bqj_pekj$%w

r]ndpih98èr:7

dpih'98opnkjc:'pdeo*?kil]juJ]ia'8+opnkjc:

dpih'98+èr:7

napqnjdpih7

y7

++àbejapda_qopkiank^fa_ppd]psehh^anapqnjà

bqj_pekj?qopkian$_qopkianÈ(_kil]juJ]ia%w

pdeo*?qopkianE@9_qopkianÈ7

pdeo*?kil]juJ]ia9_kil]juJ]ia7

y

**4.**

Now that we have created the block, we can test it by uploading it to our Popfly space. Simply run the project in Visual Studio by pressing Ctrl- F5\. Then, sign in to Popfly, and follow the prompts to upload the project.

**Creating a Restaurant Rating Mashup**

Let’s create a Popfly mashup that display top- rated restaurants on a map. The mashup consists of four blocks: user selection, geocoding, restaurant rating, and Virtual Earth. Essentially, the mashup starts by displaying two input boxes to ask the user for a city and type of cuisine.

![Image 47](index-222_1.jpg)

![Image 48](index-222_2.jpg)

![Image 49](index-222_3.png)

**218**

C H A P T E R 6 N M A S H I N G U P D A T A S E R V I C E S

The Restaurant Rating block is then searched using these parameters. Restaurants that are received by the restaurant rating block are fed into the geocoding block, which converts these details into geographic latitude and longitude coordinates. These points, along with the restaurants’ details, are sent to the Virtual Earth mapping display block, which displays the restaurants at the specified coordinates as pushpins. This mashup’s concepts are shown in Figure 6-10.

**RestaurantRatingDataServicesMashup**

**User Input**

**Restaurant Rating**

City

GetRestaurantsBy

http://www.spheregen.com/

CityAndCuisine()

dataservices/

RestaurantRating.svc

Cuisine

getLatitudeLongitudeFor

Restaurant data

Address()

addPushPin()

**YahooGeoCoding**

**Virtual Earth**

Latitude,

http://local.yahooapis.com/

Virtual Earth API

Longitude data

MapsService/V1/geocode

http://dev.virtualearth.net/

mapcontrol/

mapcontrol.ashx

**Figure 6-10.** *Restaurant Rating mashup conceptual overview* Exercise 6- 3 explains the steps to create the restaurant rating data service. The resultant code for these exercises can be found on the CD ROM provided within the folder named *RestaurantRating*. The restaurant rating data service block, as at the time of this writing, will appear on the Popfly web site in the Data category. If you can’t find the blocks online for any reason, the exercise can be reproduced by recreating all the blocks in Popfly. Again, remember that the data services block requires that you have a public- facing server to host the service.

C H A P T E R 6 N M A S H I N G U P D A T A S E R V I C E S

**219**

**EXERCISE 6- 3: CREATING THE RESTAURANT RATING DATA SERVICES BLOCK**

This aim of the restaurant rating block is to retrieve a collection of entities from the restaurant rating data service using two behpan operations for the city and cuisine. To display something meaningful to the user along with the pushpin, the block will also use the atl]jòperator to retrieve the main photo and cuisine description for the restaurant. By default, Popfly works with lists of data as untyped lists. To enhance the usability of the block, typed entity definitions will be placed into the XML file associated with the block. To avoid cross- domain issues, the data service will be called using Popfly’s capDPPLNaolkjoa method.

A restaurant rating database is used as the source of the block, and it is created using the scripts located in the Naop]qn]jpN]pejcX@]p]^]oa folder in this book’s downloadable code. If you haven’t got the code at hand, you can manually create the database structure using the entity model shown in Figure 6-11.

**Creating the Restaurant Rating Data Service**

**1.**

Create the ApressRestaurantRating database, tables, and relationship. First, go to SQL Server 2005 or 2008

and open the Query Analyzer. Click File ¢ Open File, and navigate to the CD ROM database’s o_nelpoX

OMH@@H*omh script. Press F5, and check for any errors in the script execution.

**2.**

With Query Analyzer still open, insert example records into the database. Click File ¢ Open File, and navigate to the database’s o_nelpoXOMH?na]paO_nelp*omh script. Press F5, and check for any errors in the script execution.

**3.**

Create a web application by clicking File ¢ New Web Site. Type **RestaurantRating.WebApp** as the name of this project, and click OK.

**4.**

Add an Entity Framework model item by right- clicking the project and choosing ADO.NET Entity Data Model.

Name this Naop]qn]jpN]pejcIkàh*aìt, and click OK.

**5.**

From the Entity Data Model wizard dialog, choose Generate from Database. Click Next, and click New Connection. Choose the ApressRestaurantRating database, and click Next. Select all of the tables, and click Finish.

**6.**

Add an ADO.NET data service item by right- clicking the project and choosing ADO.NET Data Service. Name this Naop]qn]jpN]pejc*or_, and click OK.

**7.**

Open the Naop]qn]jpN]pejc*or_*_o file, and grant full read access to the both the service and entity sets as shown in Listing 6-5.

**Listing 6-5.** *The Resource Permissions Access Script* qoejcOuopai7

qoejcOuopai*?khha_pekjo*Cajane_7

qoejcOuopai*@]p]*Oanre_ao7

qoejcOuopai*Hejm7

qoejcOuopai*Oanre_aIkàh*Sa^7

qoejcOuopai*Sa^7

![Image 50](index-224_1.jpg)

**220**

C H A P T E R 6 N M A S H I N G U P D A T A S E R V I C E S

j]iaol]_a=lnaoo*@]p]*Oanre_ao*Naop]qn]jpN]pejc*Sa^=ll

w

lq^he__h]ooNaop]qn]jpN]pejc6@]p]Oanre_a8=lnaooNaop]qn]jpN]pejcAjpepeao: w

++Pdeoiapdkèo_]hhàkjhukj_apkejepe]hevaoanre_a)seàlkhe_eao*

lq^he_op]pe_rkeÈjepe]hevaOanre_a$E@]p]Oanre_a?kjbecqn]pekj_kjbec%

w

_kjbec*OapAjpepuOap=__aooNqha$&(AjpepuOapNecdpo*=hhNa]`%7

_kjbec*OapOanre_aKlan]pekj=__aooNqha$&(

Oanre_aKlan]pekjNecdpo*=hhNa]`%7

y

y

**8.**

Verify that the service works correctly by right- clicking the Naop]qn]jpN]pejc*or_ file and selecting Set As Start Page. Then, press F5 to debug.

**9.**

To familiarize yourself with the entities provided by the Entity Framework, open the EDM by double- clicking Naop]qn]jpN]pejcIkàh*aìt; the EDM is shown in Figure 6-11\. Note that the restaurant entity is the main entity that will be retrieved from the block.

**Figure 6-11.** *The restaurant rating EDM*

C H A P T E R 6 N M A S H I N G U P D A T A S E R V I C E S

**221**

**10.** The restaurant rating data service should now be hosted using a public- facing server. For the purpose of this exercise we have hosted the service on dppl6++`]p]oanre_ao*oldanacaj*_ki+Naop]qn]jpN]pejc+

Naop]qn]jpOanre_a*or_.

**Creating the Restaurant Rating Popfly Block**

**1.**

Create a new Popfly block in Visual Studio by selecting File ¢ New ¢ Web Site. Select Popfly Block, and specify the project location. Type **RestaurantRatingDataServices** for the name, and click OK. Choose Basic Block from the options presented, and click Finish.

**2.**

Open the àb]qhp*tih file, and overwrite this using the XML in Listing 6-6.

**Listing 6-6.** *Restaurant Rating XML File*

8;tihranoekj9-*,aj_kèjc9Ïqpb)4Ï;:

8^hk_gtihjo6toe9dppl6++sss*s/*knc+.,,-+TIHO_dai])ejop]j_a£

toe6jkJ]iaol]_aO_dai]Hk_]pekj9dppl6++sss*lklbhu*_ki+o_dai]o+^hk_go_dai]*tò _h]oo9Naop]qn]jpN]pejc@]p]Oanre_ao:

8lnkreànJ]ia:=lnaoo8+lnkreànJ]ia:

8lnkreànQnh:dppl6++`]p]oanre_ao*oldanacaj*_ki+Naop]qn]jpN]pejc+£

Naop]qn]jpOanre_a*or_8+lnkreànQnh:

8oqccaopkqplqp9cakèolh]uejlqp9qoanejlqp+:

8klan]pekjo:

8klan]pekjj]ia9capNaop]qn]jpo>u?epu=j`?qeoeja_]hhIkà9]qpk: 8ào_nelpekj:Cap]heopkbNaop]qn]jpo>u?epu]j`?qeoeja£

8+ào_nelpekj:

8ejlqpo:

8ejlqpj]ia9?epunamqenà9pnqapula9opnejc:

8ào_nelpekj:?epusdanapdaNaop]qn]jpeohk_]pà£

8+ào_nelpekj:

8àb]qhpR]hqa:JasUkng8+àb]qhpR]hqa:

8+ejlqp:

8ejlqpj]ia9?qeoejanamqenà9pnqapula9opnejc:

8ào_nelpekj:Pdapulakb?qeoejapd]peooanrà]p£

pdaNaop]qn]jp8+ào_nelpekj:

8àb]qhpR]hqa:Pd]e8+àb]qhpR]hqa:

8+ejlqp:

8+ejlqpo:

8kqplqpo:

8kqplqpeo=nn]u9pnqapula9_qopki£

k^fa_p9Naop]qn]jp+:

8+kqplqpo:

8+klan]pekj:

8+klan]pekjo:

8k^fa_po:

8k^fa_pj]ia9Naop]qn]jp:

8beah`j]ia9Naop]qn]jpE@pula9opnejceo=nn]u9b]hoa+:

8beah`j]ia9Naop]qn]jpJ]iapula9opnejceo=nn]u9b]hoa+:

8beah`j]ia9=``naooHeja-pula9opnejceo=nn]u9b]hoa+:

**222**

C H A P T E R 6 N M A S H I N G U P D A T A S E R V I C E S

8beah`j]ia9=``naooHeja.pula9opnejceo=nn]u9b]hoa+:

8beah`j]ia9?kqjpupula9opnejceo=nn]u9b]hoa+:

8beah`j]ia9?epupula9opnejceo=nn]u9b]hoa+:

8beah`j]ia9Op]papula9opnejceo=nn]u9b]hoa+:

8beah`j]ia9Vel?kàpula9opnejceo=nn]u9b]hoa+:

8beah`j]ia9Bqhh=``naoopula9opnejceo=nn]u9b]hoa+:

8beah`j]ia9@]paKlajàpula9`]paPeiaeo=nn]u9b]hoa+:

8beah`j]ia9Bkk`pula9ejpacaneo=nn]u9b]hoa+:

8beah`j]ia9@a_knpula9ejpacaneo=nn]u9b]hoa+:

8beah`j]ia9Oanre_apula9ejpacaneo=nn]u9b]hoa+:

8beah`j]ia9?koppula9à_ei]heo=nn]u9b]hoa+:

8beah`j]ia9N]pejcpula9à_ei]heo=nn]u9b]hoa+:

8+k^fa_p:

8+k^fa_po:

8+^hk_g:

**3.**

Open the àb]qhp*fo file, and overwrite the JavaScript definitions using the code in Listing 6-7\. Thè]p]Qnh variable is used to point to the data service that we have hosted.

**Listing 6-7.** *Restaurant Rating JavaScript Definition* bqj_pekjNaop]qn]jpN]pejc@]p]Oanre_ao$%

w

pdeo*`]p]Qnh9dppl6++`]p]oanre_ao*oldanacaj*_ki+Naop]qn]jpN]pejc+£

Naop]qn]jpOanre_a*or_+Naop]qn]jp7

y

Naop]qn]jpN]pejc@]p]Oanre_ao*lnkpkpula*capNaop]qn]jpo>u?epu=j`?qeoeja£

9bqj_pekj

Naop]qn]jpN]pejc@]p]Oanre_ao capNaop]qn]jpN]pejc$_epu(_qeoeja%

w

r]nfokjPatp9ajrenkjiajp*capDpplNaolkjoa$pdeo*`]p]Qnh'£

; atl]j`9?qeoeja" behpan9$?epuam#'_epu'#%]j`£

$?qeoeja+?qeoeja@ao_am#'_qeoeja'#%(jqhh(WwGau6=__alp(£

R]hqa6]llhe_]pekj+fokjyY(jqhh%7

r]nnaolkjoa9$ar]h$$'fokjPatp*naolkjoaPatp'%%%*`7

napqnjpdeo*l]noaNaolkjoa$naolkjoa%7

y7

Naop]qn]jpN]pejc@]p]Oanre_ao*lnkpkpula*mqanu9bqj_pekj

Naop]qn]jpN]pejc@]p]Oanre_ao mqanu$mqanu%w

r]nfokjPatp9ajrenkjiajp*capDpplNaolkjoa$pdeo*`]p]Qnh';'mqanu(£

jqhh(WwGau6=__alp(R]hqa6]llhe_]pekj+fokjyY(jqhh%7

r]nnaolkjoa9$ar]h$$'fokjPatp*naolkjoaPatp'%%%*`7

napqnjpdeo*l]noaNaolkjoa$naolkjoa%7

y7

C H A P T E R 6 N M A S H I N G U P D A T A S E R V I C E S

**223**

Naop]qn]jpN]pejc@]p]Oanre_ao*lnkpkpula*l]noaNaolkjoa9

bqj_pekjNaopqn]jpN]pejc@]p]Oanre_ao l]noaNaolkjoa$naolkjoa%

w

r]nnaoqhpo9WY

r]n_qnnajpNaoqhp9wy

bkn$r]neejnaolkjoa%w

_qnnajpNaoqhp9jasNaop]qn]jp$naolkjoaWeYWNaop]qn]jpE@Y(

naolkjoaWeYWNaop]qn]jpJ]iaY(

naolkjoaWeYW=``naooHeja-Y(

naolkjoaWeYW=``naooHeja.Y(

naolkjoaWeYW?kqjpuY(

naolkjoaWeYW?epuY(

naolkjoaWeYWOp]paY(

naolkjoaWeYWVel?kàY(

naolkjoaWeYW@]paKlajàY(

naolkjoaWeYWBkk`Y(

naolkjoaWeYW@a_knY(

naolkjoaWeYWOanre_aY(

naolkjoaWeYW?kopY%7

naoqhpo*lqod$_qnnajpNaoqhp%7

y

bkn$r]ne9,7e8naoqhpo*hajcpd7e''%w

naoqhpoWeY*pkOpnejc9bqj_pekj$%w

r]nkqplqp98l:7

bkn$r]nbeahèjpdeo%w

eb$beah`99pkOpnejc%w

_kjpejqa7++@kj#podkskqplqpbknpdeobqj_pekj

y

kqplqp'9beah`'6'pdeoWbeah`Y'8^n+:7

y

kqplqp'98+l:7

napqnjkqplqp7

y7

y

napqnjnaoqhpo7

y7

Naop]qn]jp*lnkpkpula*pkOpnejc9bqj_pekj$%w

r]ndpih98èr:7

dpih'98opnkjc:'pdeo*Naop]qn]jpJ]ia'8+opnkjc:

dpih'98+èr:7

napqnjdpih7

y7

**224**

C H A P T E R 6 N M A S H I N G U P D A T A S E R V I C E S

bqj_pekjNaop]qn]jp$naop]qn]jpE@(naop]qn]jpJ]ia(]``naooheja-(

]``naooheja.(_kqjpu(

_epu(op]pa(vel?kà(`]paKlajà(bkk`(

à_kn(oanre_a(_kop(n]pejc%w

pdeo*Naop]qn]jpE@9naop]qn]jpE@7

pdeo*Naop]qn]jpJ]ia9naop]qn]jpJ]ia7

pdeo*=``naooHeja-9]``naooheja-7

pdeo*=``naooHeja.9]``naooheja.7

pdeo*?kqjpu9_kqjpu7

pdeo*?epu9_epu7

pdeo*Op]pa9op]pa7

pdeo*Vel?kà9vel?kà7

pdeo*Bqhh=``naoo9]``naooheja-'(']``naooheja.'('_kqjpu'

('_epu'('op]pa'('vel?kà7

pdeo*@]paKlajà9`]paKlajà7

pdeo*Bkk`9bkk`7

pdeo*@a_kn9à_kn7

pdeo*Oanre_a9oanre_a7

pdeo*?kop9_kop7

pdeo*N]pejc9$bkk`'à_kn'oanre_a%+/7

y7

**4.**

Now that we have created the block, let’s test it by uploading it to our Popfly space. First sign in to Popfly using the Popfly Explorer in Visual Studio.

**5.**

To publish the block to the Popfly environment from within Visual Studio, click the Popfly menu, and choose Save to Popfly. When the Popfly project dialog appears, type **RestaurantRatingDataServices** as the name of the data block, and click “Accept and Publish” and then OK. If prompted, Choose Open Local Copy.

**6.**

Run the block in Visual Studio by pressing F5\. The Popfly environment will appear in a browser, and you can click the green Run icon to start the mashup. Click Debug Console icon to see information messages.

N**Note** Full debugging capabilities are built into Popfly, so you can step into and over the blocks’ code within Visual Studio.

In Exercise 6- 4, we’ll create the other custom block, User Input.

**EXERCISE 6- 4: CREATING THE USER INPUT BLOCK**

Here are the instructions to create the User Input block: **1.**

Create a new Popfly block in Visual Studio by selecting File ¢ New ¢ Web Site. Select Popfly Block. Specify the project location, and type **RestaurantRatingUserInput** for the name. Click OK.

C H A P T E R 6 N M A S H I N G U P D A T A S E R V I C E S

**225**

**2.**

Open the àb]qhp*tih file, and overwrite the block XML using the code listed in Listing 6-8\. Then, overwrite the JavaScript definitions in àb]qhp*fo using the code in Listing 6-9\. This specifies two user HTML

input boxes and a search button event that is executed asynchronously.

**Listing 6-8.** *User Input Block XML Definition File* Tih@abejepekj

8;tihranoekj9-*,aj_kèjc9Ïqpb)4Ï;:

8^hk_gtihjo6toe9dppl6++sss*s/*knc+.,,-+TIHO_dai])ejop]j_a£

toe6jkJ]iaol]_aO_dai]Hk_]pekj9dppl6++sss*lklbhu*_ki+o_dai]o+^hk_go_dai]*tò£

_h]oo9QoanEjlqp?h]ood]oEjepe]heva9pnqa:

8lnkreànHkckQnh:+_kjpajp+_kilkjajpo+e_kjo+qoanEjlqpHkck*ljc£

8+lnkreànHkckQnh:

8^hk_gHkckQnh:+_kjpajp+_kilkjajpo+e_kjo+qoanEjlqpOmq]naHkck*ljc£

8+^hk_gHkckQnh:

8^hk_gE_kjQnh:+_kjpajp+_kilkjajpo+e_kjo+qoanEjlqp*ljc8+^hk_gE_kjQnh: 8oqccaopkqplqp9bhe_gn+:

8klan]pekjo:

8klan]pekjj]ia9cap?epu=j`?qeoeja_]hhIkà9]ouj_:

8ào_nelpekj:Napnearaopda?epu=j`?qoeja8+ào_nelpekj:

8ejlqpo+:

8kqplqpo:

8kqplqpeo=nn]u9b]hoapula9_qopkik^fa_p9?epu=j`?qeoeja+:

8+kqplqpo:

8+klan]pekj:

8+klan]pekjo:

8k^fa_po:

8k^fa_pj]ia9?epu=j`?qeoeja:

8beah`j]ia9?epupula9opnejceo=nn]u9b]hoa+:

8beah`j]ia9?qeoejapula9opnejceo=nn]u9b]hoa+:

8+k^fa_p:

8+k^fa_po:

8+^hk_g:

F]r]O_nelp@abejepekj

bqj_pekjQoanEjlqp?h]oo$%w

y7

QoanEjlqp?h]oo*lnkpkpula*ejepe]heva9bqj_pekj$%w

pdeo*`]p]Qnh9dppl6++`]p]oanre_ao*oldanacaj*_ki+Naop]qn]jpN]pejc+

Naop]qn]jpOanre_a*or_+7

++Aieppdeobenopokep_]j^akjpklkb^hk_goqoàh]pan

ajrenkjiajp*kqplqp$8èrè9qoanEjlqp>hk_g@eropuha9^]_gcnkqj`6///7

_khkn6bbb7l]`èjc6-ai7:8+èr:%7

**226**

C H A P T E R 6 N M A S H I N G U P D A T A S E R V I C E S

++CapHeopkb?epeaobnki@]p]Oanre_a

r]nfokjPatp9ajrenkjiajp*capDpplNaolkjoa$pdeo*`]p]Qnh'

?epu; knàn^u9?epuJ]ia(jqhh(WwGau6=__alp(£

R]hqa6]llhe_]pekj+fokjyY(jqhh%7

r]nnaolkjoa9$ar]h$$'fokjPatp*naolkjoaPatp'%%%*`7

r]n_qnnajpNaoqhp9wy

bkn$r]neejnaolkjoa%w

_qnnajpNaoqhp9jas?epuK^fa_p$naolkjoaWeYW?epuE@Y(

naolkjoaWeYW?epuJ]iaY(

naolkjoaWeYWOp]paY%7

=nn]u*]``$QoanEjlqp?h]oo*_epu?khha_pekj(_qnnajpNaoqhp%7

y

++CapHeopkb?qeoejaobnki@]p]Oanre_a

r]nfokjPatp9ajrenkjiajp*capDpplNaolkjoa$9£

pdeo*`]p]Qnh'?qeoeja; knàn^u9£

?qeoeja@ao_(jqhh(WwGau6=__alp(£

R]hqa6]llhe_]pekj+fokjyY(£

jqhh%7

r]nnaolkjoa9$ar]h$$'fokjPatp*naolkjoaPatp'%%%*`7

r]n_qnnajpNaoqhp9wy

bkn$r]neejnaolkjoa%w

_qnnajpNaoqhp9jas?qeoejaK^fa_p$naolkjoaWeYW?qeoejaE@Y(

naolkjoaWeYW?qeoeja@ao_Y%7

=nn]u*]``$QoanEjlqp?h]oo*_qeoeja?khha_pekj(_qnnajpNaoqhp%7

y

y7

QoanEjlqp?h]oo*lnkpkpula*cap?epu=j`?qeoeja9bqj_pekj$_]hh^]_g%w r]n_epuKlpekjo98klpekj:WAjpan?epuY8+klpekj:7

r]n_qeoejaKlpekjo98klpekj:WAjpan?qeoejaY8+klpekj:7

++>qeh`pdaklpekjheopbkn_epeao

bkn$r]ne9,7e8QoanEjlqp?h]oo*_epu?khha_pekj*hajcpd7e''%w

_epuKlpekjo'98klpekjr]hqa9#'ajrenkjiajp*

ao_]laMqkpao$QoanEjlqp?h]£

oo*_epu?khha_pekjWeY*?epuJ]ia%'#:'

QoanEjlqp?h]oo*_epu?khha_pekjWeY*?epuJ]ia£

'8+klpekj:7

y

C H A P T E R 6 N M A S H I N G U P D A T A S E R V I C E S

**227**

++>qeh`pdaklpekjheopbkn_qeoejao

bkn$r]ne9,7e8QoanEjlqp?h]oo*_qeoeja?khha_pekj*hajcpd7e''%w _qeoejaKlpekjo'98klpekjr]hqa9#'£

ajrenkjiajp*ao_]laMqkpao$QoanEjlqp£

?h]oo*_qeoeja?khha_pekjWeY*?qeoejaJ]ia%'#:'£

QoanEjlqp?h]oo*_qeoeja?khha_pekjWeY*?qeoejaJ]ia'8+klpekj:7

y

r]njqi9QoanEjlqp?h]oo*cap?epu=j`?qeoeja[?kqjpan7

++=``DPIH

`k_qiajp*capAhaiajp>uÈ$qoanEjlqp>hk_g@er%*ejjanDPIH'9

?epu68OAHA?Pè9#qoanEjlqp[cap?epuBnki@nkl`ksj#:'_epuKlpekjo'

8+OAHA?P:8>N+:'?qeoeja6

8OAHA?Pè9#qoanEjlqp[cap?qeoejaBnki@nkl`ksj#:

'_qeoejaKlpekjo

'8+OAHA?P:8>N+:'

8>QPPKJè9#qoanEjlqp[cap?epu=j`?qeoeja>qppkj#:Ck8+>QPPKJ:8>N+:7

=nn]u*]``$QoanEjlqp?h]oo*cap?epu=j`?qeoeja[?]hh^]_go(bqj_pekj$%w _]hh^]_g$jasQoanEjlqpPskR]hqao$`k_qiajp*capAhaiajp>uÈ

$qoanEjlqp[cap?epuBnki@nkl`ksj%*r]hqa(

`k_qiajp*capAhaiajp>uÈ$qoanEjlqp[cap?qeoejaBnki£

@nkl`ksj%*r]hqa%%7

y%7

QoanEjlqp?h]oo*cap?epu=j`?qeoeja[?kqjpan''7

`k_qiajp*capAhaiajp>uÈ$qoanEjlqp[cap?epu=j`?qeoeja>qppkj%*kj_he_g9£

QoanEjlqp?h]oo*cap?epu=j`?qeoeja[?]hh^]_goW,Y7

y7

bqj_pekjQoanEjlqpPskR]hqao$r]hqa-(r]hqa.%w

pdeo*?epu9r]hqa-7

pdeo*?qeoeja9r]hqa.7

pdeo*pkOpnejc9bqj_pekj$%w

napqnjpdeo*?epu'('pdeo*?qeoeja'7

y

y7

bqj_pekj?epuK^fa_p$_epuE@(_epuJ]ia(op]pa%w

pdeo*?epuE@9_epuE@7

pdeo*?epuJ]ia9_epuJ]ia7

pdeo*Op]pa9op]pa7

y7

**228**

C H A P T E R 6 N M A S H I N G U P D A T A S E R V I C E S

bqj_pekj?qeoejaK^fa_p$_qeoejaE@(_qeoejaJ]ia%w

pdeo*?qeoejaE@9_qeoejaE@7

pdeo*?qeoejaJ]ia9_qeoejaJ]ia7

y7

++=hhksiqhpelhaejop]j_ao(a]_dsepdpdaenksj_]hh^]_g6

QoanEjlqp?h]oo*cap?epu=j`?qeoeja[?kqjpan9,7

QoanEjlqp?h]oo*_epu?khha_pekj9jas=nn]u$%7

QoanEjlqp?h]oo*_qeoeja?khha_pekj9jas=nn]u$%7

QoanEjlqp?h]oo*cap?epu=j`?qeoeja[?]hh^]_go9jas=nn]u$%7

**3.**

To publish the block to the Popfly from within Visual Studio, click the Popfly menu, and choose Save to Popfly. When the Popfly project dialog appears, type **RestaurantRatingUserInput** as the name of the block, and click “Accept and Publish” followed by OK. If prompted, choose Open Local Copy.

In Exercise 6- 5, we’ll create the mashup and link the blocks together. We have taken the Yahoo Geocoding and Virtual Earth blocks from the Popfly site. In these blocks are missing from this site or are not functioning correctly at a later date, we took the liberty of ripping these blocks and placing them in this chapter’s code’s Naop]qn]jpN]pejc folder at the time of this writing, so you can use the versions of the blocks we used if you need them.

**EXERCISE 6- 5: CREATING THE RESTAURANT RATING MASHUP**

We will now create the mashup using the blocks that have been published: **1.**

Open Popfly by navigating to dppl6++sss*lklbhu*_ki.

**2.**

Create a mashup by clicking Create Mashup ¢ Mashup.

**3.**

Click the RestaurantRatingDataServices block in the My Blocks & Data section, and drag it onto the design surface.

**4.**

Click the RestaurantRatingUserInput block in the My Blocks & Data section, and drag it the design surface.

**5.**

Search the Popfly web site for the Yahoo Geocoding block and Virtual Earth blocks. Click and drag them onto the design surface as you did for the previous blocks.

**Connecting the Blocks**

**1.**

Click the right circle of the RestaurantRatingUserInput block and then click the left circle of the RestaurantRatingDataServices block to connect these two.

**2.**

Click the right circle on RestaurantRatingDataServices followed by the left circle on the Yahoo Geocoding block to connect these two blocks.

![Image 51](index-233_1.jpg)

C H A P T E R 6 N M A S H I N G U P D A T A S E R V I C E S

**229**

**3.**

Clicking on the right circle of RestaurantRatingDataServices followed by the left circle of the Virtual Earth block to connect these. Please note that you will receive a warning on connecting the blocks together, but it will go away once the Yahoo Geocoding block is connected.

**4.**

Connect the Yahoo Geocoding and Virtual Earth blocks by clicking on the right circle on the Yahoo Geocoding followed by the left circle of the Virtual Earth block.

The mashup should now look like Figure 6-12.

**Figure 6-12.** *Restaurant mashup*

**Setting the RestaurantRatingDataServices Properties**

Configure the RestaurantRatingDataServices block by clicking the wrench icon and specifying the information in Table 6-4.

**Table 6-4.** *The getRestaurantsByCityAndCuisine*

*Opeartion Values*

**Input**

**Source**

**Value**

City

RestaurantRatingUserInput

City

Cuisine

RestaurantRatingUserInput

Cuisine

**230**

C H A P T E R 6 N M A S H I N G U P D A T A S E R V I C E S

**Setting the Yahoo Geocoding Properties**

Configure the Yahoo Geocoding block by clicking the wrench icon and specifying the information in Table 6-5.

**Table 6-5.** *The getLatitudeLongitudeForAddress Value* **Inputs**

**Source**

**Value**

Address

RestaurantRatingDataServices

FullAddress

**Setting the Virtual Earth Properties**

Configure the Virtual Earth block by clicking the wrench icon and specifying the information in Table 6-6.

**Table6-6.** *The addPushpin Values*

**Inputs**

**Source**

**Value**

Latitude

YahooGeoCoding

latitude

Longitude

YahooGeoCoding

longitude

URL

[custom]

Title

RestaurantRatingDataServices

RestaurantName

Description

RestaurantRatingDataServices

[entire Restaurant object]

CenterMapOnPushpin

[custom]

true

Properties

DefaultZoomLevel

12

UsePhotoUrlAsIcon

true

**Saving and Running the Mashup**

**1.**

To save the mashup, click the Save icon and type **Restaurant** as the project name and **Restaurant** **DataServices** as the tag. Click “Accept and Save”.

**2.**

To test the mashup, click the green Run icon. The browser navigates to the mashup and should show a Virtual Earth map with two drop- down menus. Specify New York in the City field and Thai in the Cuisine field, and click OK. This focuses the Virtual Earth map on New York and place a new pushpin in the Thai restaurant’s location.

**3.**

Share the mashup by clicking the Share icon, so that we can include the mashup in a web page.

In Exercise 6- 6, the final one in this chapter, we’ll create the web page that hosts the mashup.

![Image 52](index-235_1.jpg)

C H A P T E R 6 N M A S H I N G U P D A T A S E R V I C E S

**231**

**EXERCISE 6- 6: CREATING A POPFLY WEB PAGE TO HOST THE MASHUP**

This exercise provides steps to create a simple web page to host our restaurant rating mashup within the Popfly environment.

**1.**

Create a web page in the Popfly online environment by clicking Create Stuff ¢ Web Page.

**2.**

In the web creator interface, click the page style ribbon, and click the header. In the Customize Header dialog, type **Top Restaurants in your area** as the Site Title and **Restaurant Rating Website** in the Site Slogan.

**3.**

Change the theme of the web site by clicking Theme, selecting “Food and Beverage”, and choosing one the theme’s pictures.

**4.**

Change the default zones by clicking on Zone 1\. Click the Layout icon, and specify Single Area.

**5.**

Add the mashup by clicking Zone 1, selecting Mashup icon, and choosing Restaurant Rating.

**6.**

Save the web page by clicking the Save icon. Type **Restaurant Rating Website** for the title and **Restaurant** **Data Services Website** for the tag, and click Accept and Save.

**7.**

Test the web page by clicking the preview icon. The final mashup web page should look like the one shown in Figure 6-13.

**Figure 6-13.** *Our mashup on a web page*

**232**

C H A P T E R 6 N M A S H I N G U P D A T A S E R V I C E S

**Enterprise Mashups**

Although mashups started as a consumer phenomenon, some credible examples bring the advantages of mashup while addressing corporate concerns over security, governance, and enterprise- ready architecture. Mashups can help corporations embrace Web 2.0 ideals by leveraging existing SOA investments and improving time to market for online services that would typically take years to complete.

Web 2.0 technologies such as wikis, tags, and mashups are increasingly being used to breathe new life into corporations, and this trend has been dubbed “Enterprise 2.0.” An enterprise mashup can contain anything important to a corporation and can contribute directly or indirectly to its bottom line. Enterprise mashups can affect all parts of the business from information workers to sales and management.

Mashups help maintain data integrity and facilitate the use of one view of a system: His-torically, employees have often used multiple spreadsheets to store data from numerous line of business (LOB) systems. If the LOB is updated, this data change must be manually added to the spreadsheet. If, for example, sales data spreadsheets were slow in being updated, incorrect financial decisions might be made.

A mashup in the enterprise environment could be a solution born from a specific problem isolated to a single user or a specific issue. In time, other users may also wish to use or build on the mashup, and the mashup might evolve considerably. For example, assume a manager must approve an expense report. In normal circumstances, managers just click OK to approve the report, and that’s the end of story. However, what if a manager is needs a business intelligence view of the current budget and data from an LOB system to make an intelligent decision about a questionable expense report? The business intelligence, LOB data, and expense report could be mashed together on a single page so that the manager has all the facts before clicking the OK button.

Here are a few more ideas for enterprise mashups to solve common problems that might be faced by department and industry vertical:

s *Sales*

s 9OUREGOINGTOACONFERENCEANDYOUWANTTOKNOWWHETHERANYONEFROMYOUR

LinkedIn or Facebook network is also going to attend.

s 9OUREUSINGAPOPULARONLINESALESMANAGEMENTTOOLSUCHAS3ALESFORCECOMOR

Microsoft CRM 4.0, and you want to know if any of your leads have direct or indirect associations are also LinkedIn or Facebook friends.

s 9OUWANTTOMAPYOURLEADSONTOAMAPTOSEEHOWTOBESTDISTRIBUTEYOURSALES

team.

s *Human resources*

s 9OURHUMANRESOURCESYSTEMHASDIRECTACCESSTOJOBAPPLICANT,INKED)NPROFILES

to search for people who are known experts in their field as voted by the LinkedIn community.

s $IRECTACCESSTOVIEWJOBLISTINGSANDCANDIDATESFROMANUMBEROFJOBSITES

s *Real estate*: You want to view current properties that are available in a certain area.

s *Supply chain distributer*: See your supply chain inventory levels on a map and the logistics data stored in a system such as Microsoft Dynamics NAV.

C H A P T E R 6 N M A S H I N G U P D A T A S E R V I C E S

**233**

**Security**

The key issue with enterprise mashups is security. If companies are creating dynamic services that use data from multiple resources, the data will require a federated security model to access these services (clean separation between the service and the client and the associated authentication and authorization procedures). Microsoft is currently working on its cloud- computing platform that will provide some of these services such as the federated security model; we’ll cover cloud computing the Chapter 9.

**Data Services**

Data Services will be used as a key enabler in an enterprise mashup environment. If you wanted to expose data from your legacy CRM application based on Oracle or DB2, you could simply use the entity framework and expose a Data Services layer as a RESTFul service. If SOA best practices are followed, data services, along with traditional services, can be placed within a repository store such as Universal Description Discovery Integration (UDDI). This UDDI will, in turn, provide a set of reusable components that software developers and managers can use to locate services that can be mashed together.

**SharePoint**

The next version of SharePoint will reportedly contain built- in AJAX libraries support and will most likely contain Popfly- like capabilities for creating enterprise mashups. Mashups can also be created using SharePoint 2007\. IDV Solutions (dppl6++sss*èrokhqpekjo*_ki) has created a tool called Visual Fusion Server that can be used to connect to multiple enterprise sources, data files, spreadsheets, and so on to leverage these within a SharePoint dashboard; you can see a demonstration at dppl6++skjànokbpdasknh`*èrokhqpekjo*_ki+àb]qhp*]olt.

**Summary**

Mashups have been listed as one of the top strategic technologies that will change how users interact with the web over the next five years. “Strategic technologies,” as defined by leading market research company Gartner (who every year lists the top five strategic technologies), are those that could disrupt IT or business, often require a significant investment, and could cripple organizations if adopted too late.

Mashups come in two flavors: user- based mashups and enterprise mashups. User- based mashups are often created by nonprogrammers who typically use one of the mashup environments described in this chapter, like Popfly, to create mashups that will be shared with friends and family in social networking web sites. Enterprise mashups are used in the corporate space and must have tighter security, because companies need to control how employees and other consumers access their data. Enterprise mashups empower users to make decisions on using the most up-to- date data and remove the reliance on IT to create numerous, customized data interfaces. However, before implementing enterprise mashups, companies first need to invest in SOA and centralized dashboards.

**234**

C H A P T E R 6 N M A S H I N G U P D A T A S E R V I C E S

And here are a couple of potential sources of profit in mashups: s #OMPANIESMIGHTSPECIALIZEINCREATINGMASHUPWIDGETSFORCONSUMERS

s #OMPANIESSPECIALIZINGIN$ATAASA3ERVICE$AA3 SOLUTIONSSUCHASBACKINGUPCOM-mon data source databases, Excel, Word, etc.; see Chapter 9 for more information.

s !DVERTISEMENTSPACEMIGHTBESOLDONINTERESTINGMASHUPS

s #OMPANIESCOULDSPECIALIZEINPROVIDINGENTERPRISEMASHUPINFRASTRUCTURESERVICES

such as delivering technology that stores and runs mashups. A decent example of one company that is doing this is JackBe (dppl6++sss*f]_g^a*_ki).

However, for mashups to reach their full potential requires a shift in the mindset of typical nonprogrammers: they need to begin to think of mashup editors as a way to manage their data. Most everyday users have data on different media, web sites, databases, and so, and mashups provide a way of having a single view of this data. Marketing dollars will need to be spent by big companies, so that users could see how easily mashups can be created and how mashups help in everyday situations such as going to the movies, eating out, or planning a vacation.

C H A P T E R 7

Silverlight 2.0 Solutions

**T**he most common way to create a web site is to present HTML web pages back to the user for rendering in a browser. Chapter 5 describes how developing applications that render HTML

content has evolved over the last decade; it details how ASP.NET can be employed to render HTML server side using data returned from ADO.NET data services, and how client- side AJAX

techniques can be used to consume data services within the browser to manipulate the HTML

DOM. In this chapter we are going to look at an alternative technology for creating web sites called Silverlight, and how to consume data services within Silverlight solutions.

In order to work through the examples in this chapter, you will need to ensure the following software is installed on your computer:

s 6ISUAL3TUDIOAND.%4&RAMEWORK3ERVICE0ACK

s -ICROSOFT3ILVERLIGHT4OOLSFOR6ISUAL3TUDIO30

s -ICROSOFT%XPRESSION"LEND30

N**Note** You’ll find links to download all the software listed here at dppl6++oehranhecdp*jap+CapOp]npà+.

The Silverlight Tools for Visual Studio 2008 SP1 download includes the Visual Studio tooling for Silverlight, the Silverlight 2 SDK, and the development runtime of the Silverlight 2 plug- in that enables debugging support in Visual Studio.

**The Web Application Spectrum**

The fact that HTML is as old as the Internet itself makes it a ubiquitous markup language understood by all browsers (albeit with varying results in different browsers). The ubiquitous nature of HTML is its strength, but as a markup language it does have limitations; HTML

web pages are normally based around a flow layout, where content will best fit the size of THEBROWSERWINDOWANDTHETEXTSIZEOFTHEBROWSER"EYONDTHISTHEREISLITTLECONTROLOVER

content layout, and typography is limited to flow from left to right. Image content does not scale smoothly when a user zooms in because images are served from raster- based file for-MATSSUCHAS')&OR*0'IMAGES WHICHMEANSTHEYAREMADEUPOFFIXEDPIXELS4HEREARE

graphic design limitations to HTML, because it expects content to be rendered only in rect-angular boxes, and beyond static images, there is little support for rich interactive content such as animation, audio, or video.

**235**

**236**

C H A P T E R 7 N S I L V E R L I G H T 2 . 0 S O L U T I O N S

As web applications have evolved and matured, demand has grown for richer user experiences. AJAX techniques that manipulate the HTML DOM client side provide a richer experience than traditional server- side applications, but content is still limited by HTML itself. Requirements that demand richer content have driven the adoption of new technologies that augment (4-,CONTENTWITHRICHERMEDIA4ECHNOLOGIESTHATMEETTHESEREQUIREMENTSINCLUDE&LEXAND

Silverlight, which are used to deliver a new breed of web applications commonly known as Rich Internet Applications (RIAs).

What is the cost of a richer user experience? Primarily, it is limiting your target audience to specific browsers and devices; unless a user has the Silverlight plug- in installed, he will not be able to view Silverlight content. However, the Silverlight plug- in is a lightweight download, ANDMUCHLIKE&LASHITISBECOMINGINCREASINGLYCOMMONPLACEONANENDUSERSCOMPUTER

The Silverlight plug- inCURRENTLYWORKSONLYON)NTERNET%XPLORER&IREFOXAND3AFARIBROWSERS

(on both Windows and Mac operating systems). This accounts for the vast majority of computers out there, but if you need to target all browsers, operating systems, and devices (including mobile devices), you will need to stick to HTML content until Silverlight is supported on other browsers and operating systems.

The second cost of a richer user experience is bandwidth; a site with only rich content will undoubtedly cause longer download times when an application is first accessed. As broadband becomes increasingly common, this is less of an issue, but even then it still needs to be considERED&ORTHISREASONITCANBEUSEFULTOMIX3ILVERLIGHTCONTENTWITH(4-,WHEREITSUFFICES

BECAUSETHISREDUCESTHEPAYLOADOFTHEAPPLICATIONSPAGES

7ITHSOMANYCHOICESFORWEBAPPLICATIONDEVELOPMENTNOWATDEVELOPERSFINGERTIPSIT

can be somewhat daunting to decide which technologies to apply to your application. One WAYTOVIEWTHISISASASPECTRUMOFPRESENTATIONTECHNOLOGIESASSHOWNIN&IGURE

Most Browsers / Devices

Limited Browsers / De vices

Lower Bandwidth

Higher Bandwidth

Limi ted User Experience

Richest User Experience

HTML

ASP.NET

ASP.NET AJAX

Silverlight

WPF

**Figure 7-1.** *The web application spectrum*

&ORTHEMAJORITYOFDEVELOPMENTSTHEOPTIONSATEITHERENDOFTHISSPECTRUMWILLBETOO

limiting to justify the cost of development. Therefore, this book concentrates on the middle three options. ASP.NET and AJAX solutions were described in Chapter 5\. The rest of this chapter describes Silverlight and how to consume data services from Silverlight applications.

**Light Up the Web**

Silverlight is a relatively new technology that installs a cross-browser- compatible plug- in to a browser to run Silverlight content from within an HTML page. Silverlight uses its own XML- based markup language called XAML to render content within the plug- in. Silverlight 8!-,MARKUPISASUBSETOFTHATOFFEREDBY7INDOWS0RESENTATION&OUNDATION70& used to develop rich user experiences on the Windows platform. XAML offers many benefits over traditional HTML; content is rendered using vector graphics, which means that the content

C H A P T E R 7 N S I L V E R L I G H T 2 . 0 S O L U T I O N S

**237**

scales correctly to the size of the window it is being rendered in. XAML provides much more control over content layout than HTML, which means that your application can respond more effectively to sizing a browser window across different screen resolutions. XAML also provides much more support for rich media, such as streaming video and animation to provide richer user experiences.

3ILVERLIGHTWASFIRSTRELEASEDINASVERSION3ILVERLIGHTUSES8!-,MARKUPTO

PRESENTCONTENTTHATISCONTROLLEDUSINGCODEWRITTENIN*AVA3CRIPT3ILVERLIGHTBUILDSUPON

the capabilities of XAML markup and replaces the interpreted JavaScript code model with compiled code that runs on the browser within the Silverlight common language runtime (CLR), much like native .NET applications run with the .NET CLR. This compiled code can be WRITTENUSINGANYNATIVE.%4LANGUAGESUCHAS#OR6".%45SINGCOMPILEDCODEPROVIDES

many benefits over the JavaScript model; compiled code provides much improved performance over JavaScript, and the object- oriented constructs of a language such as C# make for much more maintainable solutions than can be achieved using JavaScript. An additional benefit for web developers used to developing ASP.NET applications is that the development paradigm and design- time experience now feel very familiar, with a markup language similar to ASP.NET markup and a code- behind file written in C# or 6".%4

Compiled code running in the Silverlight CLR runs against a lightweight version of the

.%4&RAMEWORK4HISFRAMEWORKFOLLOWSANIDENTICALNAMESPACESTRUCTURETOITSBIGGERPARENT

but only appropriate classes remain available within Silverlight. So for example, the Ouopai*

Oanre_aIkàh namespaceUSEDBY7#&STILLEXISTSWITHIN3ILVERLIGHTBUTONLYFORTHEPURPOSEOF

CONSUMINGSERVICESTHUSCLASSESUNDERTHISNAMESPACETHATAREUSEDIN.%4TODEVELOP7#& services are not available within Silverlight. Likewise, the Ouopai*Sej`kso*?kjpnkho namespace USEDBY70&EXISTSBUT70&8!-,FEATURESNOTSUPPORTEDIN3ILVERLIGHT8!-,HAVE been removed.

**Silverlight Controls**

Much like ASP.NET webSITES3ILVERLIGHTAPPLICATIONSHAVEACLEAN separation of concerns BETWEENCONTENTCONTAINEDINMARKUPANDCODETOHANDLELOGICFORTHECONTENT!3ILVERLIGHT

application is constructed of user controls, each of which consists of XAML markup and a code-behind file (written in C# in our examples).

8!-,ISASPECIFICFORMATOF8-,USEDBYBOTH3ILVERLIGHTAND70&APPLICATIONSASAMARKUP

language. The significance of using a markup language is that it creates a familiar paradigm for web designers and developers to collaborate in a similar fashion to working on traditional HTML

WEBPAGES5SINGMARKUPLANGUAGESMAKESITEASYTOCREATEDESIGNTIME793)79'TOOLING4HE

3ILVERLIGHTTOOLSFOR6ISUAL3TUDIO provide such an experience for developers, while ExpresSION"LEND30PROVIDESADESIGNTIMEEXPERIENCETAILOREDFORDESIGNERS"OTHPRODUCTSAREABLE

TOWORKAGAINSTTHESAME6ISUAL3TUDIOSOLUTIONWHICHMEANSTHATDESIGNERSANDDEVELOPERSCAN

work side by side during the project cycle to deliver solutions in the most productive manner possible.

Silverlight user controls are composed of other controls in XAML markup. Silverlight provides a rich set of prebuilt controls out of the box, and like ASP.NET you can use these controls TOCOMPOSEYOUROWNUSERCONTROLSTOREUSEELEMENTSOFYOURAPPLICATIONSDESIGN!TTHEROOT

of a Silverlight application is a startup object, which is the root user control to execute when a Silverlight application is executed by the plug- in from an object element in an HTML web

**238**

C H A P T E R 7 N S I L V E R L I G H T 2 . 0 S O L U T I O N S

page. This is normally the L]ca*t]ih file that is created when a new Silverlight application is created, but it can be changed from within the project properties if necessary.

Silverlight control properties are set in XAML markup as element attributes much like ASP.

NET markup. However, unlike ASP.NET markup, the declarative syntax uses XML namespaces.

All Silverlight controls ultimately inherit from the Ouopai*Sej`kso*?kjpnkho*?kjpnkh class, which provides control properties that are common to all controls. Most importantly, the ?kjpnkh class includes the J]ia property, used to identify an instance of a control in XAML. Identifying a control in XAML means that you are able to reference the control in the code- behind. The

?kjpnkhCLASSSPROPERTIESAREDEFINEDUNDERTHE8-,NAMESPACEdppl6++o_dai]o*ie_nkokbp*

_ki+sejbt+.,,2+t]ih, which by default is declared in XAML using the name t. Thus, by default, the J]ia property is declared in XAML using the syntax t6J]ia9?kjpnkhJ]ia.

Some Silverlight controls are contained in additional assemblies from core Silverlight

&RAMEWORK4HESECANBEFOUNDINTHE3ILVERLIGHT3$+3ILVERLIGHTASSEMBLIESCANBEREF-erenced in much the same way as referencing any other .NET assembly. Controls used from additional referenced assemblies are referenced in XAML using additional XSD namespace references.

XAML provides an additional markup concept to those familiar with markup languages like HTML; nested XAML controls can use a feature called **Attached Properties**, which means that the markup for a child control can set the properties of a parent container control. This feature can provide clearer markup for nested controls; for example, a Cnè control can define the layout rows and columns in markup, and then child controls of the Cnè control do not have to be declared underneath each row and column, as each child control can refer to the attached property within its own markup.

,ISTINGSHOWSSOMEEXAMPLE8!-,MARKUPTHATINCLUDESACnè control and @]p]Cnè control. The @]p]Cnè control is referenced in markup using an additional XML namespace defined at the top of the XAML as `]p], and the @]p]Cneùses attached properties to place the control within the second row of the Cnè layout control.

**Listing 7-1.** *Example XAML Markup*

8Qoan?kjpnkhtihjo6`]p]9_hn)j]iaol]_a6Ouopai*Sej`kso*?kjpnkho7

]ooai^hu9Ouopai*Sej`kso*?kjpnkho*@]p]

t6?h]oo9=lnaoo*@]p]*Oanre_ao*?qopkianOanre_a*Oehranhecdp?heajp*L]ca tihjo9dppl6++o_dai]o*ie_nkokbp*_ki+sejbt+.,,2+t]ih+lnaoajp]pekj tihjo6t9dppl6++o_dai]o*ie_nkokbp*_ki+sejbt+.,,2+t]ih

Sèpd931,Daecdp91,,:

8Cnèt6J]ia9H]ukqpNkkp>]_gcnkqj`9Sdepa:

8Cnè*Nks@abejepekjo:

8Nks@abejepekjDaecdp90,+:

8Nks@abejepekjDaecdp9&+:

8+Cnè*Nks@abejepekjo:

***

8`]p]6@]p]Cnèt6J]ia9?qopkiano@]p]Cnè

Cnè*Nks9-=qpkCajan]pa?khqijo9B]hoa

EpaioOkqn_a9w>ejèjcIkà9KjaS]uyI]ncej9-,

Sèpd921,Dknevkjp]h=hecjiajp9Habp:

***

C H A P T E R 7 N S I L V E R L I G H T 2 . 0 S O L U T I O N S

**239**

8+`]p]6@]p]Cnè:

8+Cnè:

8+Qoan?kjpnkh:

**Layout Controls**

One core feature that XAML improves upon over HTML is more control over layout, and how the interface will render and resize when the parent window size is changed by a user. This is achieved in XAML by the use of layout controls that inherit the Ouopai*Sej`kso*?kjpnkho*

L]jah base class. Layout controls can be nested and used together to provide complete control OVERHOWYOURUSERCONTROLWILLRENDERWHENITISRESIZED4ABLELISTSTHELAYOUTCONTROLS

provided by Silverlight and describes how they are used.

**Table 7-1.** *Core Silverlight Layout Controls*

**Silverlight Control**

**Description**

Cnè

Provides a grid layout based on rows and columns to place child controls

?]jr]o

Provides a canvas layout based on specific coordinates of the canvas Op]_gL]jah

Provides a stack layout for child controls based on the size of container The Cneànd ?]jr]o controls will be familiar concepts to developers used to writing HTML, because the Cneìs akin to writing table- based markup and the ?]jr]o is similar to absolute positioning. However, the Op]_gL]jah layout is a concept not available in HTML at all. It enables you to render child controls using either a horizontal or vertical stack (based on the setting of the Kneajp]pekj property). Each stacked child control can be set to fill the space THATTHESTACKCONTROLISSETTOOCCUPY&OREXAMPLEIFYOUHADTWONa_p]jcha controls set horizontally within the Op]_gL]jah control, they would each fill up half the width of the Op]_gL]jah CONTROLSSPACE

**Input Controls**

Silverlight providesMANYCONTROLSAKINTOTHOSEYOUFINDINAN(4-,OR!30.%4FORM4ABLE

lists the most commonly used data input controls in Silverlight and details what the equivalent HTML element would be where appropriate.

**Table 7-2.** *Core Silverlight Input Controls*

**Silverlight Control**

**Description**

>qppkj

Provides a simple button control similar to an input button element.

Heop>kt

Provides a list box of items for selection, similar to a select element.

Patp>kt

Provides a text input box similar to an input text element.

?da_g>kt

Provides a check box similar to an input check box element.

N]èk>qppkj

Provides a radio button similar to an input radio button element.

O_nkhh>]n

Provides a scrollbar to a region of layout. There is no HTML equivalent.

Oheàn

Provides a slider control. There is no HTML equivalent.

**240**

C H A P T E R 7 N S I L V E R L I G H T 2 . 0 S O L U T I O N S

**Shape Controls**

Shape controls in Silverlight allow you to create shapes to present content in. These shapes are rendered as vector graphics, meaning that they scale appropriately depending on their size.

Shape controls inherit from the Ouopai*Sej`kso*?kjpnkho*Od]la base class4ABLELISTSTHE

shape controls available in Silverlight.

**Table 7-3.** *Core Silverlight Shape Controls*

**Silverlight Control**

**Description**

Na_p]jcha

Renders a rectangle shape

Aheloa

Renders an elipse shape

Heja

Renders a straight line

L]pd

Defines a path of vector coordinates to make up a shape

The final shape listed here is a special shape called a L]pd control. The L]pd control is special because it defines a series of coordinates that make up an exact shape of any variety, including shapes containing curves. This enables a new level of design freedom from that capable in (4-,9OUCANCONSIDERTHENa_p]jcha, Aheloa, and Heja controls as predetermined paths; in FACTITISPOSSIBLEIN%XPRESSION"LENDTOCONVERTANYONEOFTHESESHAPESINTO a path, which you can then change into an irregular shape.

**Data Binding**

Data binding is as important in Silverlight as it is in ASP.NET; it enables developers to glue TOGETHERTHEAPPLICATIONSPRESENTATIONWITHTHEUNDERLYINGDATAWITHOUTWRITINGLINESOFERROR

prone code to achieve it. In all data binding scenarios, an application will have data represented in an object or collection of objects. A property of a source object can be bound to property of any Silverlight XAML element, by writing an expression in XAML markup. Additionally, some controls support the ability to bind to collections of objects, using binding expressions on the properties of template child elements.

**Binding Single Object Properties**

A property of a source object can be bound to any dependency property of a control that inherits from Ouopai*Sej`kso*Bn]iaskngAhaiajp9OUCANEXPRESSTHEBINDINGUSING8!-, markup such as the following:

8Patp>ktt6J]ia9iuPatp>ktPatp9w>ejèjcIuLnklanpu(Ikà9KjaS]uy+: This example binds the Patp>ktCONTROLSPatp property to a source object property called IuLnklanpu!CONTROLSPROPERTYBINDINGCANUSEANYONEOFTHREEMODES

s KjaPeia binding

s KjaS]u binding

s PskS]u binding

C H A P T E R 7 N S I L V E R L I G H T 2 . 0 S O L U T I O N S

**241**

KjaPeia binding means that after being initially bound, updates to the underlying SOURCEOBJECTARENOTREFLECTEDINTHECONTROLSPROPERTYKjaS]u binding means that updates FROMTHESOURCEOBJECTSPROPERTYAREREFLECTEDINTHECONTROLSPROPERTYBUTCHANGESMADE

TOTHECONTROLSPROPERTYARENOTREFLECTEDINTHESOURCEOBJECTPskS]u binding means that UPDATESTOPROPERTIESINEITHERTHECONTROLSPROPERTYORTHESOURCEOBJECTSPROPERTYARE

refreshed on both sides. In order to use PskS]u binding, the source object must implement the EJkpebuLnklanpu?d]jcaìnterface.

)NADDITIONTODECLARATIVELYBINDINGASOURCEOBJECTSPROPERTYTOACONTROLSPROPERTYIN

XAML as described previously, you must also write some code in the code- behind to relate the control to the instance of the source object you want to bind to. To achieve this you need to set EITHERTHECONTROLSOkqn_a property or the @]p]?kjpatp property in the code- behind. These two mechanisms work in the same way, except that all child properties of a parent control inherit the same @]p]?kjpatpPROPERTY)FTHECONTROLSBINDINGSOURCEISANOBJECTEXPOSEDBYANOTHER

control, the source will most likely be set in XAML markup; otherwise the binding source is MOSTLIKELYTOBESETINCODE&OREXAMPLETHEPatp>kt control XAML listed previously may have its Okqn_a property set using the following code:

Patp>kt*Okqn_a9IuK^fa_p7

In this code, IuK^fa_p would contain a property called IuLnklanpu used in the controls Patp property binding.

**Binding to Collections**

In addition to binding single objects to individual properties, Silverlight enables you to bind to any collection that implements the EAjqian]^ha interface. Silverlight provides a set of controls THATSUPPORTBINDINGTOCOLLECTIONS4ABLELISTSTHECORE3ILVERLIGHTCONTROLSTHATCANBINDTO

collections of data.

**Table 7-4.** *Silverlight Data Bound Controls*

**Silverlight Control**

**Description**

Epaio?kjpnkh

"INDSITEMSTOAREPEATERWITHNOSPECIFIEDDESIGN

Heop>kt

"INDSITEMSINTOALISTCONTROL

P]^?kjpnkh

"INDSITEMSINTOATABSTRIPCONTROL

@]p]Cnè

"INDSITEMSTOATABLESTYLELISTCONTAININGCOLUMNSOFDATA

"OTHTHEHeop>kt and P]^?kjpnkh controls inherit from the Ouopai*Sej`kso*?kjpnkho*

Epaio?kjpnkh class. To implement data binding, the @]p]?kjpatp property of the control needs to be set to a collection implementing the EAjqian]^haINTERFACE5NLIKE!30.%4THEREISNO

need to explicitly execute a @]p]>ej` method; items are automatically bound to the collection.

Silverlight controls that bind to collections are also able to implement two- way data binding. This means that not only can a control such as the @]p]Cnè bind to data read from a collection, but the grid can also push updates to the data made in the grid directly back to the collection. To enable two- way data binding, the collection being bound to must implement the EJkpebu?khha_pekj?d]jcaìnterface (with each item in the collection implementing the EJkpebuLnklanpu?d]jcaìnterface) and the EpaioOkqn_a property of a control must be set to two- way binding. A good collection type to use for two- way binding is the

**242**

C H A P T E R 7 N S I L V E R L I G H T 2 . 0 S O L U T I O N S

Ouopai*?khha_pekjo*K^fa_pIkàh*K^oanr]^ha?khha_pekj8P: class, because it implements the EJkpebu?khha_pekj?d]jcaìnterface. The K^oanr]^ha?khha_pekj8P: class inherits the

?khha_pekj8P: type and therefore behaves similarly to a Heop8P: collection.

The controls listed previously are able to implement templating, much like data bound controls in ASP.NET. Templating gives you the freedom to render whatever child controls you see fit to render for each item in a collection. Silverlight provides many specific types for templating, which all inherit from the Ouopai*Sej`kso*Bn]iaskngPailh]pa class.

**Consuming Services**

3ILVERLIGHTIS a great technology for providing a rich user experience in web applications, but it would not be very useful if you were unable to consume services easily to work with the DATAYOUAREUSINGTOPRESENTBACKTOAUSER&ORTUNATELY3ILVERLIGHTPROVIDESCOMPREHENSIVE

support for consuming services over HTTP, whether they are SOAP, RESTful, or plain old XML

(POX) services.

No matter what kind of service you are consuming, all service requests made by Silverlight must occur asynchronously. The reason for this is to ensure that threads on the browser are not locked for any longer than necessary; this is the same reason that service requests made on AJAX pages are always made asynchronously. An asynchronous pattern involves having a callback method to handle the response from the service request once it is returned to the browser.

Depending on the type of service you are consuming, you need to handle service calls USINGADIFFERENTPARTOFTHE3ILVERLIGHTFRAMEWORKWHICHCLOSELYFOLLOWSTHE.%4&RAMEWORK

API for consuming services. The three categories of service you may call are s 3/!0SERVICES

s !$/.%4DATASERVICES

s !LLOTHER2%34AND0/8SERVICES

**Consuming SOAP Services**

Silverlight supportsTHECONSUMPTIONOFBASICPROFILE3/!0SERVICESIN7#&THESEAREEND-points configured to use the >]oe_Dppl>ejèjc). SOAP services are consumed by generating A7#&CLIENTPROXYSERVICEREFERENCE INYOUR3ILVERLIGHTAPPLICATIONUSING6ISUAL3TUDIOIN

exactly the same way as you would to consume a SOAP service for using a .NET client.

7HENA7#&CLIENTPROXYISCREATEDINA3ILVERLIGHTAPPLICATIONTHECLIENTCONFIGURATIONIS

stored in a configuration file called Oanre_aNabanaj_ao*?heajp?kjbec. This XML file contains THE7#&CLIENTENDPOINTCONFIGURATIONWHICHISIDENTICALTOTHECONFIGURATIONYOUWOULDSEE

INANY.%47#&CLIENTCONFIGURATIONFILEFORTHESAMESERVICEENDPOINT

Consuming the SOAP service using the generated proxy is the same as making the service CALLFROMANY.%47#&CLIENTEXCEPTTHATSERVICEOPERATIONSCANONLYBECALLEDASYNCHRO-nously. Therefore, you need to wire up an asynchronous event handler for when the service responds to the asynchronous request.

One final word of caution; SOAP faults are not supported in Silverlight. This is due to security restrictions in the browser that stop the Silverlight plug- in from seeing any SOAP faults.

C H A P T E R 7 N S I L V E R L I G H T 2 . 0 S O L U T I O N S

**243**

**Consuming ADO.NET Data Services**

The Silverlight3$+DOWNLOADEDASPARTOFTHE3ILVERLIGHT4OOLSFOR6ISUAL3TUDIO30

contains several additional Silverlight assemblies that you can add to your Silverlight application when required. Once of these additional assemblies is the Ouopai*@]p]*Oanre_ao*?heajp assembly, which is a version of the ADO.NET Data Services client library, compiled against the Silverlight CLR.

The Silverlight version of the ADO.NET Data Services client library works in an identical manner to the .NET version, with the exception that synchronous calls to ADO.NET Data Services are not supported. This means that client proxy classes generated using @]p]Or_Qpeh*ata CANBEADDEDDIRECTLYINTOA3ILVERLIGHTAPPLICATION"ECAUSE3ILVERLIGHTPROVIDESSUPPORTFOR

,).1THECOMPLETE,).1TO52)SYNTAXFORCALLINGDATASERVICESREMAINSTHESAME

If you attempt to call the data service using the generated proxy synchronously, you will receive a JkpEilhaiajpaÀt_alpekj from the client assembly. This is because synchronous calls are not supported in Silverlight. In order to execute the call to the data service asynchronously, you must

s -AKEACALLTOTHEDATASERVICEASNORMALUSINGA,).1QUERY

s #ASTTHERESULTVARIABLEFROMTHISQUERYTOANEWVARIABLEOFTYPE@]p]Oanre_aMqanu8P:, where P is the entity type of each item in the LINQ result set.

s #ALLTHE>acejAta_qpa method against the @]p]Oanre_aMqanu8P: variable, passing in a new =ouj_?]hh^]_g delegate into the method.

s )MPLEMENTTHECALLBACKMETHODTAKINGATYPEE=ouj_Naoqhp as an argument, which you can then use to examine the response.

s 7ITHINTHECALLBACKMETHODCASTTHERESULTARGUMENTTOTHETYPE@]p]Oanre_aMqanu8P:, and call the AjÀta_qpa method to return the result from the service call.

The result from the asynchronous callback is of type EAjqian]^ha8P:, so it can be easily bound to a Silverlight control that supports data binding, such as the @]p]Cnè control.

,ISTINGSHOWSEXAMPLECODETOCALLADATASERVICEANDTHENBINDTHERESPONSETOTHE

query in an asynchronous callback.

**Listing 7-2.** *Consuming a Data Service Asychronously from Silverlight Code* lner]parkeÀta_qpaOa]n_d$opnejcoa]n_dPatp%

w

++_na]pa_heajplnktu

?qopkianAjpepeaò]p]Oanre_a9jas?qopkianAjpepeao$

jasQne$?qopkian@]p]Oanre_a*or_(QneGej`*Nah]pera%%7

++mqanù]p]oanre_aqoejcHEJM

r]n_qopkiano9bnki_ej`]p]Oanre_a*?qopkiano*Atl]j`$O]hqp]pekj%

*Atl]j`$Cajàn%

sdana_*H]opJ]ia*?kjp]ejo$oa]n_dPatp%

oaha_p_7

**244**

C H A P T E R 7 N S I L V E R L I G H T 2 . 0 S O L U T I O N S

@]p]Oanre_aMqanu8?qopkian:_qopkianMqanu9

$@]p]Oanre_aMqanu8?qopkian:%_qopkiano7

++ata_qpapdamqanu]ouj_dnkjkqohu

_qopkianMqanu*>acejAta_qpa$jas=ouj_?]hh^]_g$KjOa]n_d?kilhapa%(

_qopkianMqanu%7

y

rkèKjOa]n_d?kilhapa$E=ouj_Naoqhpnaoqhp%

w

++Cap]nabanaj_apkpdaMqanu

@]p]Oanre_aMqanu8?qopkian:_qopkianMqanu9

$@]p]Oanre_aMqanu8?qopkian:%naoqhp*=ouj_Op]pa7

++]ooecjnaoqhpopk_qopkiano_khha_pekj*

?qopkiano9_qopkianMqanu*AjÀta_qpa$naoqhp%*PkHeop$%7

y

lq^he_Heop8?qopkian:?qopkiano

w

cap

w

napqnj$Heop8?qopkian:%?qopkiano@]p]Cnè*@]p]?kjpatp7

y

oap

w

?qopkiano@]p]Cnè*@]p]?kjpatp9r]hqa7

y

y

**Consuming Other REST and POX Services**

"ECAUSETHERE is no standard way that other REST and POX services are described (like a WSDL

or an ADO.NET data service iap]52) CONSUMINGOTHER2%34AND0/8SERVICESISALITTLE

harder to achieve because you cannot generate a service proxy to consume.

To communicate with other REST and POX services, you need to use the Sa^?heajp and DpplSa^Namqaop classes under the Ouopai*Jap namespace. The Sa^?heajp class is used to make HTTP GET requests, while the DpplSa^Namqaop class is used to make HTTP requests against all other HTTP verbs.

As with all other Silverlight service requests, the response must be dealt with in an asynchronous callback. The response must be parsed as there is no client proxy to handle deserializing the response.

&ORSERVICESTHATRETURNDATAIN8-,FORMATTHEREARETWOOPTIONSFORHANDLINGTHERESPONSE

9OUCANUSETHEOuopai*Tih*Oane]hev]pekj*TihOane]hevan class to deserialize the response into a type you define in your solution (you can use TO@*ata to generate the type for you based on the response XML). Alternatively, you can use LINQ to XML to parse the response XML.

C H A P T E R 7 N S I L V E R L I G H T 2 . 0 S O L U T I O N S

**245**

&ORSERVICESTHATRETURNDATAIN*3/.FORMATYOUCANUSETHE7#&

@]p]?kjpn]_pFokjOane]hevan class to deserialize the response into a type you define in your solution.

**Handling Cross- Domain Requests**

As with AJAX solutions, service requests made from Silverlight solutions require the service endpoint to exist on the same domain name as the client web page for security reasons.

Silverlight does provide a mechanism enabling cross- domain requests to services. This mechanism is based on the **service** declaring that it can be called publicly across domains.

4HISFEATUREISNOTHINGNEW&LASHHASUSEDSUCHAMECHANISMFORALONGTIME

To enable Silverlight clients to access a service across a different domain, the service must expose either a _nkoòki]ej*tih file or a _heajp]__aoolkhe_u*tih file"OTHOFTHESEFILESMUST

EXISTINTHEROOTOFASERVICESHOSTWEBSITE4HE_nkoòki]ej*tihFILEISFAMILIARTO&LASHDEVEL-OPERSBECAUSEITISTHESAMEFILEUSEDTODECLAREASERVICEFORPUBLICCONSUMPTIONBY&LASH

4HEREFOREADDINGTHISFILETOYOURSERVICEWILLENABLENOTONLY3ILVERLIGHTCLIENTSBUTALSO&LASHCLI-ents to call your service across domains. An example _nkoòki]ej*tihFILEISSHOWNIN,ISTING

**Listing 7-3.** *An Example crossdomain.xml File* 8;tihranoekj9-*,;:

8@K?PULA_nkoo)`ki]ej)lkhe_u

OUOPAIdppl6++sss*i]_nkiaè]*_ki+tih+`pò+_nkoo)`ki]ej)lkhe_u*`p`: 8_nkoo)`ki]ej)lkhe_u:

8]hhks)]__aoo)bnkìki]ej9sss*ukqnoepa*_ki+:

8]hhks)]__aoo)bnkìki]ej9ukqnoepa*_ki+:

8]hhks)]__aoo)bnkìki]ej9&*]jkpdanoepa*knc+:

8+_nkoo)`ki]ej)lkhe_u:

The second supported file format to enable cross- domain requests to your service is a file called _heajp]__aoolkhe_u*tih. This is a Silverlight- only file, but it provides more functionality than the more broadly supported _nkoòki]ej*tih file, because it enables you to LIMITCROSSDOMAINACCESSTOSPECIFIC52)PATHSINYOURSERVICESWEBSITE!N example _heajp]__aoolkhe_u*tih file isSHOWNIN,ISTING

**Listing 7-4.** *An Example clientaccesspolicy.xml File* 8;tihranoekj9-*,aj_kèjc9qpb)4;:

8]__aoo)lkhe_u:

8_nkoo)`ki]ej)]__aoo:

8lkhe_u:

8]hhks)bnki:

8`ki]ejqne9dppl6++_heajp`ki]ej*_ki+:

8+]hhks)bnki:

8cn]jp)pk:

8naokqn_al]pd9+lq^he_)oanre_ao+ej_hqà)oq^l]pdo9pnqa+:

8+cn]jp)pk:

8+lkhe_u:

8+_nkoo)`ki]ej)]__aoo:

8+]__aoo)lkhe_u:

**246**

C H A P T E R 7 N S I L V E R L I G H T 2 . 0 S O L U T I O N S

**Web Page Interoperability**

)N*OHN$ONNE wrote the famous phrase “No man is an island, entire of itself.” The same is true for a Silverlight application; it is a good citizen of a web page that may well contain HTML

and JavaScript in addition to Silverlight content. In fact, if bandwidth is a consideration in the architecture of your application, you will certainly want to think about using HTML content augmented with Silverlight content instead of presenting all your content in Silverlight. This solution gives the best of what both mediums have to offer.

9OUCANINTEROPERATEBETWEENAN(4-,PAGEAND3ILVERLIGHTCONTENTINBOTHDIRECTIONS

from Silverlight managed code to the HTML DOM and from JavaScript into methods in your managed code. These two interoperability options enable certain architectural scenarios for designing your web application:

s **Manipulating the HTML DOM using C# in managed code**&OREXAMPLEYOUCOULD

render the results from a data service call into HTML.

s **Calling into a C# method from JavaScript**&OREXAMPLEYOUCOULDCALLINTOAMETHOD

that executed business logic in managed code or executed some presentation logic against a Silverlight control.

There is a performance boost you will gain from running logic in compiled managed code in C# as opposed to interpreted JavaScript. There are also maintainability benefits from using an object- oriented language like C# over a procedural language. However, the extensible and flexible nature of JavaScript as a functional language has made it hugely popular, and for sim-PLELOGICITISAPRODUCTIVELANGUAGETOWORKWITH9OUMAYALSOHAVESKILLSETREASONSFORHAVING

a bias of one of these languages over the other. Whatever your situation, the interoperability that Silverlight provides enables you to choose the option that best fits your circumstances.

**Accessing the HTML DOM from Managed Code**

Silverlight provides access to the HTML from managed code via the Ouopai*Sej`kso*>nksoan namespace. The Dpih@k_qiajpOBJECTEXPOSESTHEWEBPAGES(4-,$/-THATTHE3ILVERLIGHT

content is hosted in. A reference to the Dpih@k_qiajp object can be obtained by accessing the DpihL]ca*@k_qiajp static property. The Dpih@k_qiajp object provides the CapAhaiajp>uÈ

method for obtaining references to elements (typed as DpihAhaiajp) in the HTML DOM.

The DpihAhaiajp object contains two methods called CapLnklanpu and OapLnklanpu for getting and setting element properties in the HTML DOM. Additionally, the methods CapOpuha=ppne^qpa and OapOpuha=ppne^qpa get and set CSS style properties. HTML DOM

events can also be handled in managed code by calling the =pp]_dArajp method of the DpihAhaiajp object, where you instantiate a new ArajpD]j`han8DpihArajp=nco: delegate TOHANDLETHEEVENT,ISTINGSHOWSA3ILVERLIGHTCONTROLCODEBEHINDTHATACCESSESTHE

HTML DOM.

**Listing 7-5.** *Accessing the HTML DOM from the Silverlight Code- Behind* qoejcOuopai7

qoejcOuopai*Sej`kso*?kjpnkho7

qoejcOuopai*Sej`kso*>nksoan7

j]iaol]_a=lnaoo*@]p]*Oanre_ao*OehranhecdpDpihO]ilhaw

C H A P T E R 7 N S I L V E R L I G H T 2 . 0 S O L U T I O N S

**247**

lq^he_l]npe]h_h]ooL]ca6Qoan?kjpnkhw

lner]paDpih@k_qiajp`k_qiajp7

lq^he_L]ca$%w

Ejepe]heva?kilkjajp$%7

`k_qiajp9DpihL]ca*@k_qiajp7

`k_qiajp*CapAhaiajp>uÈ$EjlqpPatp>kt%*OapLnklanpu$èo]^hà(b]hoa%7

`k_qiajp*CapAhaiajp>uÈ$EjlqpPatp>kt%*Oap=ppne^qpa$r]hqa(

Pdeopatpeooapbnkii]j]cà_kà*%7

++=`àrajpd]j`hanbkn^qppkj*

DpihAhaiajpoa]n_d>qppkj9`k_qiajp*CapAhaiajp>uÈ$Oa]n_d>qppkj%7

oa]n_d>qppkj*=pp]_dArajp$kj_he_g(

jasArajpD]j`han8DpihArajp=nco:$KjOa]n_d>qppkj?he_gà%%7

y

rkèKjOa]n_d>qppkj?he_gà$k^fa_poajàn(DpihArajp=ncoa%w

DpihAhaiajpejlqpPatp>kt9`k_qiajp*CapAhaiajp>uÈ$EjlqpPatp>kt%7

ejlqpPatp>kt*Oap=ppne^qpa$r]hqa(ejlqpPatp>kt*Cap=ppne^qpa$r]hqa%

*PkQllan$%%7

y

y

Silverlight also enables you to call JavaScript methods from managed code by calling the DpihL]ca*Sej`ks*Ejrkga method, passing in the name of your JavaScript method as a string, FOLLOWEDBYTHEMETHODSARGUMENTLIST&OREXAMPLE

DpihL]ca*Sej`ks*Ejrkga$iuF]r]O_nelpBqj_pekj(r]ne]^haKja(r]ne]^haPsk%7

This code would call a JavaScript function called iuF]r]O_nelpBqj_pekj, passing in two objects into the functions arguments named r]ne]^haKja and r]ne]^haPsk.

**Accessing Silverlight Managed Code from JavaScript**

9OUCAN expose method of your Silverlight control to the web page so that you can call into your managed code from JavaScript.

The method of achieving this is largely attribute driven; you first add the WO_nelp]^haPulaY

attribute to the Silverlight controls class to mark the control as being accessible by JavaScript.

Next you need to expose a name to identify the Silverlight content through the HTML

DOM. To do this you need to call the DpihL]ca*NaceopanO_nelp]^haK^fa_p method, passing INASTRINGTOIDENTIFYTHE3ILVERLIGHTCONTROLANDAREFERENCETOIT&OREXAMPLETHECODEMIGHT

read DpihL]ca*NaceopanO_nelp]^haK^fa_p$Iu?kjpnkh(pdeo%7.

Any method you wish to expose from your Silverlight control needs to have the WO_nelp]^haIai^anY attribute attached to it. Once this is done, you are now ready to call these methods from JavaScript.

To call a Silverlight method from JavaScript, you must obtain a reference to the object element using the capAhaiajp>uÈ method. So for example, if you want to execute a managed code

**248**

C H A P T E R 7 N S I L V E R L I G H T 2 . 0 S O L U T I O N S

method from JavaScript called IuIapdk` from the object element called oehranhecdp?kjpnkh, and you register your scriptable Silverlight control with the name Iu?kjpnkh, you would call oehranhecdp?kjpnkh*_kjpajp*Iu?kjpnkh*IuIapdk`$%7 in JavaScript.

**Debugging Silverlight Code**

6ISUAL3TUDIOPROVIDES support for debugging Silverlight applications, providing a similar experience to debugging any other .NET code. In order to debug Silverlight applications, you need to ensure that you have the developer version of the Silverlight plug- in installed, which ISINSTALLEDASPARTOFTHE3ILVERLIGHT4OOLSFOR6ISUAL3TUDIO-AKESURETHATYOUDONOT

install the release version of the Silverlight plug- in over the top of this installation, or you lose DEBUGGINGSUPPORTIN6ISUAL3TUDIO

Silverlight debugging works in exactly the same way as debugging any other .NET application. Code is debugged from the compiled code file (XAP file), which is contained in the

?heajp>ej folder of the web site hosting the Silverlight application (the Silverlight project will place the XAP file in the folder for you when the Silverlight project is built).

**EXERCISE 7- 1: BUILDING AN ADO.NET DATA SERVICES CLIENT IN SILVERLIGHT**

In this exercise, you will create a Silverlight application hosted in a web site that will consume a data service that is hosted within the same web site. Because the client and the service are contained within the same domain, there is no need to add cross- domain configuration to the service. You can download the files you need for this exercise from the Apress web site (dppl6++sss*]lnaoo*_ki+^kkg+okqn_a_kà); the files comprise a web site containing the same customer data service used in Chapter 5, without any ASP.NET client code. You will add a new Silverlight application, host it in the same web site, and develop a Silverlight client that consumes the service and binds the result data to a @]p]Cnè control. This exercise is deliberately similar to the exercises in Chapter 5 so that you can compare the markup and code for a similar use case. Ensure that you have the developer version of the Silverlight plug- in installed so that you can debug the application.

**1.**

Open the starting solution in Visual Studio and view the ?qopkian@]p]Oanre_a*or_ file in the browser to make sure that the service is working correctly. Try out a couple of queries in the browser to test that database connectivity is functioning correctly.

**2.**

Right-click the ?heajp folder and select Add ¢ New Project from the context menu. Select the Silverlight Application template from the dialog box, name the application =lnaoo*@]p]*Oanre_ao*

?qopkianOanre_a*Oehranhecdp?heajp, and click OK. The Add Silverlight Application dialog box will appear, as shown in Figure 7-2.

![Image 53](index-253_1.jpg)

C H A P T E R 7 N S I L V E R L I G H T 2 . 0 S O L U T I O N S

**249**

**Figure 7-2.** *The Add Silverlight Application dialog box* **3.**

This dialog box enables you to create a new web site to host the application or link the application to an existing web site. You are going to host the Silverlight application in the existing web site, which is selected by default as shown in Figure 7-2\. Notice that check boxes also exist to add a test page to the existing web site. This will generate a web page with the appropriate HTML markup to host your Silverlight application.

Leave all the default options selected and click OK. Visual Studio will work for a few seconds while it creates a new Silverlight application and makes the appropriate changes to the web site.

**4.**

Once finished, Visual Studio will open the L]ca*t]ih file from the new created Silverlight application (which can be seen in Solution Explorer in the ?heajp folder). The designer shows a split view, with the canvas displayed in the top part of the page and the underlying XAML markup shown below it. Right- clicking anywhere in the designer and selecting View Code will bring up the C# code- behind for the L]ca*t]ih file.

**5.**

Check the solution builds without error. Navigate to the web site within Solution Explorer. Examine the two page files that have been created for you (=lnaoo*@]p]*Oanre_ao*?qopkianOanre_a*

Oehranhecdp?heajpPaopL]ca*]olt and =lnaoo*@]p]*Oanre_ao*?qopkianOanre_a*

Oehranhecdp?heajpPaopL]ca*dpi). These test pages contain the plumbing needed to host a Silverlight application in a web page using either ASP.NET markup or HTML markup. Also notice that the web site now contains a ?heajp>ej folder, containing the file =lnaoo*@]p]*Oanre_ao*?qopkianOanre_a*

Oehranhecdp?heajp*t]l. This file is the compiled Silverlight assembly that will run in the host web site.

**6.**

You are now going to add some XAML markup to the L]ca*t]ih file to lay out the control. While you could do this in Visual Studio, Expression Blend provides better design- led tooling. You can work on the same solution in both Visual Studio and Expression Blend simultaneously to take advantage of the best of both environments. Open Expression Blend and in the Project tab click Open Project. Navigate to the solution file (=lnaoo*@]p]*Oanre_ao*?qopkianOanre_a*ohj) and click Open.

**7.**

The Expression Blend screen is divided into three areas: the toolbox is on the left, the design surface is in the middle, and the option tabs are on the right. Click the Project tab. All the solutions files will be visible in this tab. Navigate to the L]ca*t]ih file and open it so it appears in the design surface. If you click the Split tab, you will be able to view the XAML markup created as you change the design surface.

![Image 54](index-254_1.jpg)

**250**

C H A P T E R 7 N S I L V E R L I G H T 2 . 0 S O L U T I O N S

**8.**

By default the XAML contains one single Cnè control to lay out content. You are going to create two rows on content within this grid, the first of which will contain two columns. Click the Selection tool in the toolbox (the first icon in the toolbox) and double- click in the middle of the canvas. In the Objects and Timeline pane, you can see the Cnè control named H]ukqpNkkp is selected.

**9.**

Notice the rulers to the top and left of the canvas on the design surface. As you move your mouse down the left side and along the top, an orange line will appear and move with your mouse. This line represents where a Cnè row or column will be created when you click the mouse. Move the mouse down the left edge to create two rows as shown in Figure 7-3.

**Figure 7-3.** *The Page.xaml file in Expression Blend after creating two rows in the Grid* *control*

**10.** Notice the Nks@abejepekj markup that has been created in the XAML window. You want the second of these two rows to size to the remaining space, by setting the Daecdp property to &. This can be achieved by either editing the XAML or clicking the small arrow icon to the side of the left margin on the first row.

**11.** Add a new Cnè control from the toolbox to the design surface by double- clicking the Cnè control (the Cnè control is three icons up from the bottom of the toolbox). Delete the Dknevkjp]h=hecjiajp, I]n) cej, and Sèpd properties from the generated XAML. In the XAML window, add the markup Cnè*Nks9, to the Cneèlement to explicitly state that this grid will appear within the first row of the outer grid. Double-click the new created Cnè control in the Object and Timeline pane so that the grid is selected (it will be highlighted yellow).

**12.** On the design surface, move the mouse over the top rule area and create a column near the right margin of the canvas. Make the first column star sized so that when the canvas is made wider, the first column stretches to fit the space.

C H A P T E R 7 N S I L V E R L I G H T 2 . 0 S O L U T I O N S

**251**

**13.** Add a Patp>kt control from the toolbox to the first column of the first row by drawing it within the column to fill the space. In the Properties tab, set the name of the control to be Oa]n_dPatp>kt. Delete the text from the Common Properties pane. Add the property Cnè*?khqij9, to the Patp>kt XAML to specify that the control will appear in the first column of the parent Cnè.

**14.** Repeat the preceding step for a >qppkj control, but placing it in the second column, naming the button Oa]n_d>qppkj, and setting the Patp property to Ck (the Patp property can be found under common properties in the Properties pane). The overall XAML should now look like the following listing. Save the page and close Expression Blend.

8Qoan?kjpnkh

t6?h]oo9=lnaoo*@]p]*Oanre_ao*?qopkianOanre_a*Oehranhecdp?heajp*L]ca tihjo9dppl6++o_dai]o*ie_nkokbp*_ki+sejbt+.,,2+t]ih+lnaoajp]pekj tihjo6t9dppl6++o_dai]o*ie_nkokbp*_ki+sejbt+.,,2+t]ih

Sèpd931,Daecdp91,,:

8Cnèt6J]ia9H]ukqpNkkp>]_gcnkqj`9Sdepa:

8Cnè*Nks@abejepekjo:

8Nks@abejepekjDaecdp90,+:

8Nks@abejepekjDaecdp9&+:

8+Cnè*Nks@abejepekjo:

8CnèCnè*Nks9,I]ncej93:

8Cnè*?khqij@abejepekjo:

8?khqij@abejepekjSèpd9&+:

8?khqij@abejepekjSèpd91,+:

8+Cnè*?khqij@abejepekjo:

8Patp>ktCnè*?khqij9,t6J]ia9Oa]n_dPatp>kt+:

8>qppkjCnè*?khqij9-t6J]ia9Oa]n_d>qppkj?kjpajp9Ck+:

8+Cnè:

8+Cnè:

8+Qoan?kjpnkh:

**15.** Switch back to Visual Studio and reopen the edited L]ca*t]ih file. You are going to add a @]p]Cnè control to the bottom row. Open the XAML page (showing the XAML markup) and place the cursor just before the end of the closing Cnè tag of the Cnè control named H]ukqpNkkp. In the toolbox, double- click the

@]p]Cnè control to add the control to the H]ukqpNkkp control. Visual Studio will automatically add an XML namespace to the top of the XAML markup that refers to the Ouopai*Sej`kso*?kjpnkho*@]p]

assembly. By default this will be referenced using the XML namespace tihjo6`]p]. Notice that markup for the @]p]Cnè control has been added near the bottom of the XAML as 8`]p]6@]p]Cnè: 8+`]p]6@]p]Cnè:.

**16.** Add a Cnè*Nks property to the @]p]Cnè so that it is positioned in the second row of the grid. Name the @]p]Cnè control ?qopkiano@]p]Cneànd set the =qpkCajan]pa?khqijo property to pnqa.

The @]p]Cnè markup should now read 8`]p]6@]p]Cnèt6J]ia9?qopkiano@]p]CnèCnè*

Nks9-=qpkCajan]pa?khqijo9Pnqa:8+`]p]6@]p]Cnè:.

**17.** In order for the @]p]Cnè to bind to data you will return from the data service call, you need to set the binding mode on the EpaioOkqn_a property. Add the EpaioOkqn_a property to the XAML markup and set it to KjaS]u binding. The property should read EpaioOkqn_a9w>ejèjcIkà9KjaS]uy.

**252**

C H A P T E R 7 N S I L V E R L I G H T 2 . 0 S O L U T I O N S

**18.** You are going to add a click event handler to the >qppkj control. Move the cursor into the >qppkj control markup and add a ?he_g event to the markup, following the IntelliSense to generate the event handler in code. Select View Code to see the event handler Oa]n_d>qppkj[?he_g created in C#.

**19.** You need to reference the ADO.NET Data Services Silverlight client library within your application in order to be able to call a data service. In Solution Explorer, navigate to the Silverlight application project nabanaj_ao folder. Right- click the folder and select Add Reference. From the .NET tab in the dialog that appears, select the Ouopai*@]p]*Oanre_ao*?heajp assembly and click OK.

**20.** The =lnaoo*@]p]*Oanre_ao*?qopkianOanre_a*@]p]?heajp console application project already contains a generated data service proxy file called ?qopkian@]p]Oanre_a*_o. Copy this file into the Silverlight application so that the application can reference a client proxy for your data service.

**21.** In the L]ca*t]ih*_o code- behind file, add a using declaration to use the ?qopkianIkàh namespace.

This is the namespace of the client proxy. Also, add a namespace to use the Ouopai*@]p]*Oanre_ao*

?heajp namespace.

**22.** Add a new method to the code called Ata_qpaOa]n_d and change the button’s click event handler so that it looks like the following code:

lner]parkeÒa]n_d>qppkj[?he_g$k^fa_poajàn(NkqpaÀrajp=ncoa%

w

++cappdapatpbnkipdaoa]n_dpatp^kt

opnejcoa]n_dPatp9Oa]n_dPatp>kt*Patp7

Ata_qpaOa]n_d$oa]n_dPatp%7

y

lner]parkeÀta_qpaOa]n_d$opnejcoa]n_dPatp%

w

++PK@K6Ata_qpaOa]n_ddana

y

**23.** Now you need to add code to call the data service via the client proxy. To do this you will add code to the Ata_qpaOa]n_d method, which must call the data service asynchronously using a callback method you will call KjOa]n_d?kilhapa. The code for the implemented Ata_qpaOa]n_d method is shown here: lner]parkeÀta_qpaOa]n_d$opnejcoa]n_dPatp%

w

++_na]pa_heajplnktu

?qopkianAjpepeaò]p]Oanre_a9jas?qopkianAjpepeao$

jasQne$?qopkian@]p]Oanre_a*or_(QneGej`*Nah]pera%%7

++mqanù]p]oanre_aqoejcHEJM

r]n_qopkiano9bnki_ej`]p]Oanre_a*?qopkiano*Atl]j`$O]hqp]pekj%

*Atl]j`$Cajàn%

sdana_*H]opJ]ia*?kjp]ejo$oa]n_dPatp%

oaha_p_7

C H A P T E R 7 N S I L V E R L I G H T 2 . 0 S O L U T I O N S

**253**

@]p]Oanre_aMqanu8?qopkian:_qopkianMqanu9

$@]p]Oanre_aMqanu8?qopkian:%_qopkiano7

++ata_qpapdamqanu]ouj_dnkjkqohu

_qopkianMqanu*>acejAta_qpa$jas=ouj_?]hh^]_g$KjOa]n_d?kilhapa%(

_qopkianMqanu%7

y

rkèKjOa]n_d?kilhapa$E=ouj_Naoqhpnaoqhp%

w

++PK@K6D]j`hà]p]oanre_a_]hh^]_gdana

y

**24.** Within the KjOa]n_d?kilhapa method you will assign the search result to a ?qopkiano collection property you will define in your code. This property will handle data binding to the @]p]Cnè control to present the data, by setting the collection to the @]p]Cnè control’s @]p]?kjpatp property. The code for the implemented KjOa]n_d?kilhapa method and the ?qopkiano property is shown in the following listing: rkèKjOa]n_d?kilhapa$E=ouj_Naoqhpnaoqhp%

w

++Cap]nabanaj_apkpdaMqanu

@]p]Oanre_aMqanu8?qopkian:_qopkianMqanu9

$@]p]Oanre_aMqanu8?qopkian:%naoqhp*=ouj_Op]pa7

++]ooecjnaoqhpopk_qopkiano_khha_pekj*

?qopkiano9_qopkianMqanu*AjÀta_qpa$naoqhp%*PkHeop$%7

y

lq^he_Heop8?qopkian:?qopkiano

w

cap

w

napqnj$Heop8?qopkian:%?qopkiano@]p]Cnè*@]p]?kjpatp7

y

oap

w

?qopkiano@]p]Cnè*@]p]?kjpatp9r]hqa7

y

y

**25.** Build the solution and view the test page in the browser. Enter the text **smi** into the text box and click the Go button. The search results from the data service query should appear bound to the @]p]Cnè, as shown in Figure 7-4.

![Image 55](index-258_1.jpg)

**254**

C H A P T E R 7 N S I L V E R L I G H T 2 . 0 S O L U T I O N S

**Figure 7-4.** *Running the Silverlight client and querying the data service* **26.** When you run the application, you will notice that the @]p]Cnè does not correctly show the value of properties such as Cajàn and O]hqp]pekj, because these are not POCO properties, and by default the @]p]Cnè control will cast their value to a string. To fix this issue, you need to turn off autogenerated columns and define your column data bindings explicitly. Open the L]ca*t]ih file markup. Set the =qpkCajan]pa?khqijo property to b]hoa and add explicit data columns with member bindings to each property you want to return in the grid. Change the @]p]Cnè control markup to look like the following listing:

8`]p]6@]p]Cnèt6J]ia9?qopkiano@]p]CnèCnè*Nks9-

=qpkCajan]pa?khqijo9B]hoa

EpaioOkqn_a9w>ejèjcIkà9KjaS]uy

I]ncej9-,Sèpd921,Dknevkjp]h=hecjiajp9Habp:

8`]p]6@]p]Cnè*?khqijo:

8`]p]6@]p]CnèPatp?khqijDa]àn9?qopkianÈ

>ejèjc9w>ejèjc?qopkianÈy+:

8`]p]6@]p]CnèPatp?khqijDa]àn9BenopJ]ia

>ejèjc9w>ejèjcBenopJ]iay+:

8`]p]6@]p]CnèPatp?khqijDa]àn9H]opJ]ia

>ejèjc9w>ejèjcH]opJ]iay+:

![Image 56](index-259_1.jpg)

C H A P T E R 7 N S I L V E R L I G H T 2 . 0 S O L U T I O N S

**255**

8`]p]6@]p]CnèPatp?khqijDa]àn9@]paKb>enpd

>ejèjc9w>ejèjc@]paKb>enpdy+:

8`]p]6@]p]CnèPatp?khqijDa]àn9Cajàn

>ejèjc9w>ejèjcCajàn*CajànJ]iay+:

8`]p]6@]p]CnèPatp?khqijDa]àn9O]hqp]pekj

>ejèjc9w>ejèjcO]hqp]pekj*O]hqp]pekj@ao_nelpekjy+:

8+`]p]6@]p]Cnè*?khqijo:

8+`]p]6@]p]Cnè:

**27.** Change the Qoan?kjpnkh Sèpd and Daecdp properties to be 750 and 500 pixels, respectively, to allow the larger @]p]Cnè results to display correctly. Build the solution and view the test page in the browser, again searching for a last name containing the text “smi.” Note how the Cajàn and O]hqp]pekj columns show the correct information, and that column headers are no longer named after the property names.

Figure 7-5 shows the running application.

**Figure 7-5.** *The Silverlight application after custom DataGrid columns are defined* In this exercise you have built a simple Silverlight application that consumes a data service to search for customers.

**256**

C H A P T E R 7 N S I L V E R L I G H T 2 . 0 S O L U T I O N S

**Summary**

The aim of this chapter is not only to describe how to consume ADO.NET data services from Silverlight client applications, but also to make you think about when you should apply Silverlight as a technology to build richer user experiences for web applications, and just as importantly, when you should apply other technologies, such as the server- side ASP.NET or AJAX techniques described in Chapter 5.

A key takeaway from this chapter is that there is no one-size-fits- all approach to developing web applications, where a single technology is “better” than another. A more considered approach to web development is to view these technologies as a confluence, where each technology has strengths and weaknesses; the task (as always) that we face as developers is to understand when to best apply a technology to exploit the features that it has to offer. As with REST and SOAP services, these technologies are not in competition; they are complementary to each other, each suited to a different purpose. Any thinking to the contrary is gross simplifi-cation, which leads to misuse.

Silverlight can be applied to your web application developments in one of the following three ways:

s "UILDINGANENTIREWEBSITEFRONTENDUSING3ILVERLIGHTPROVIDINGTHERICHESTBUTALSO

heaviest, user experience

s !UGMENTINGAN(4-,PAGEDELIVEREDUSING!30.%4ANDOR!*!8 WITHRICH3ILVER-light content and driving business logic and service calls from AJAX

s !UGMENTINGA3ILVERLIGHTPAGEWITH(4-,CONTENTANDDRIVINGBUSINESSLOGICANDSER-vice calls from within Silverlight

Each of these scenarios has strengths and weaknesses, but one thing to consider is that the vast majority of applications developed using any one of these paradigms will require communication with services if the software needs to do anything beyond just delivering a rich user EXPERIENCE&OREACHSCENARIOLISTEDHERE!$/.%4$ATA3ERVICESPROVIDESTHEIDEALTARGET

technology for developing RESTful services that surface data from a data source.

C H A P T E R 8

Using ADO.NET Data Services

with BizTalk

**I**n Chapter 4 we explored how we could implement ADO.NET data services on top of existing assets such as a WCF (Windows Communication Foundation) SOAP service or a .NET API. We explained how an ADO.NET Data Services layer that used a LINQ to SQL provider could negate a lot of “legacy” .NET code and would create a cleaner business tier. This works well when the assets are .NET based, but what if these assets are on a legacy system that can only be accessed using a complex API or, worse still, the system isn’t Windows based? Time for us to introduce Microsoft BizTalk Server. This is Microsoft’s Enterprise Application Integration (EAI) tool that comes with a collection of adapters you can use to access these assets. In addition to adapters, it contains a comprehensive suite of tools to assist with workflow, business rules, and transformation services. It also supports various messaging standards such as EDI, SWIFT, and HIPAA, discussed briefly later in the chapter. If we are able to consume data services within BizTalk, we can use the data exposed by the data service to interact with BizTalk’s extensive set of messaging features.

**Why BizTalk?**

So why are we writing about BizTalk exactly and why is BizTalk relevant to ADO.NET Data Services? Let’s look at the problem. When data is spread across multiple Line of Business (LOB) systems, such as accounting data in a JD Edwards system and invoicing data in a SAP system, it becomes difficult to create a process, which has to span these systems. This is where BizTalk comes in. BizTalk has a set of tools that can be used to orchestrate processes to create one reusable business process. In the future, one or more of these systems could have an endpoint that is a data service. This could occur when a data service is put on top of a legacy database or when an external vendor has decided to do this. Therefore, we should be able to consume a data service within BizTalk so that it can be used within a wider business process.

**257**

**258**

C H A P T E R 8 N U S I N G A D O . N E T D A T A S E R V I C E S W I T H B I Z T A L K

**BIZTALK FOR THE MASSES**

We are throwing a Windows Server Enterprise product into the mix that many readers may not have experience with. So before we provide a step-by- step exercise of how to go about consuming a data service with BizTalk, we’ll give a brief 101 introduction of this nearly ten-year- old product and what it’s used for.

Microsoft BizTalk Server isn’t as rare as you think; currently, it is used by 7,000 customers across the globe, including 90 percent of the Fortune 100 companies. Since its introduction in 2000, it has sparked a revolution in the integration industry. This is partly because of the ease of use of the product. In its first release, the focus of the product was to provide something that was able to transform data from one form to another using a simple mapping tool. This version of BizTalk was COM based and came with a few adapters that supported basic protocols such as FILE, FTP, and SMTP. The second major release of BizTalk was in 2004\. This was one of the first products to be written fully in a .NET language, and it came with enterprise class features.

The product has a rich feature set that includes the following areas: s **Orchestrations**: Orchestrations are used to compose system endpoints that fit into a business workflow.

A Visual Studio design tool is used to create an orchestration from many different shapes: send, receive, delay, parallel actions, and so forth. The definition of an orchestration is then deployed as an XML file into a SQL Server database (BizTalk management database). The orchestration process is controlled by the BizTalk runtime engine, which dehydrates/rehydrates (deserializes/serializes) the orchestration from a SQL

Server database using message subscription rules.

s **Schema designer**: BizTalk works best with XSD XML files. The schema designer is a Visual Studio design tool that is used to create XSD- compliant schemas. These schemas are then used by BizTalk to validate XML messages. The schema designer also contains a flat file extension that can be used to define other types of formats such as flat files. The flat file format is mapped to the XSD schema, which BizTalk then uses to transform a flat file into an XML representation.

s **BizTalk Mapper**: *The BizTalk Mapper is another Visual Studio design tool used to provide the transformation rules between two message schemas. The BizTalk “map” can then be used as part of an orchestration to transform an incoming message to another specific endpoint format.*

 *s **Business Activity Monitoring**: Business Activity Monitoring (BAM) consists of a set of tools that allows certain parts of messages to be tracked by a SQL Server database. These parts can then be used as part of a cube to provide business intelligence reporting for management. An example could be to track an order and date received. A report could then be produced to see how many orders have been received during a certain month.

s **Business rules**: The business rules engine allows you to create business rule policies that are executed when a message is being processed by the BizTalk engine. A business rule could be to check that an order number exists in a Line of Business system using complex validation rules involving one or more XML elements. The business rules composer design- time tool is employed to develop these rules in a visual format using various sources such as XML files, databases, and .NET objects.

s **WCF/Web Services Wizard**: The Web Services and WCF Wizards allow you to expose an orchestration or a set of schemas as a service endpoint.

s **Support for various messaging protocols and standards**: BizTalk supports a wide range of messaging protocols such as HTTP, TCP, FILE, and FTP. The messaging standards supported include EDI, SWIFT, RosettaNet, HIPPA (EDI subset), and HL7 (EDI subset).

C H A P T E R 8 N U S I N G A D O . N E T D A T A S E R V I C E S W I T H B I Z T A L K

**259**

Two of the product’s primarily selling points are its ability to scale out to meet business needs and its extensive support of connecting systems. Scaling of BizTalk is achieved by its publish-and- subscribe architecture pattern, where the core engine would decide on which processes to activate on each server within the server farm. BizTalk Server 2006 R2 is the current version of the product, and it includes an additional set of features such as support for WCF, WS- *, an array of Line of Business adapters, and even support for the Radio Frequency Identification (RFID) protocol. BizTalk 2009 will be latest version of the product, to be released in 2009\. It will align the product with Visual Studio 2008 and .NET Framework 3.5\. In addition, there will be increased support for EDI and SWIFT message types.

N**Note** You might be interested in other books that cover BizTalk in greater detail, such as *BizTalk* *2006 Recipes* by Mark Beckner et al. (Apress, 2006); Some titles provide in- depth analysis of specific features in BizTalk such as *Pro EDI in BizTalk Server 2006 R2*, also by Mark Beckner (Apress, 2007).

**Publish-and-Subscribe Architecture**

The most important aspect to understand about BizTalk is that it uses publish-and- subscribe architecture. This is an EAI pattern that allows systems to be loosely coupled.

**WHAT ARE ENTERPRISE INTEGRATION PATTERNS?**

Similar to a software design pattern an Enterprise Application Integration pattern is an architecture technique that aims to provide best practices to solve well- known obstacles associated with message processing issues. Various EAI patterns tackle areas such as message ordering, message routing, splitting a message into many parts, message transformation, enriching message content, and so forth. Some of the well- known patterns include the Aggregator and the Scatter- Gather pattern. The Aggregator pattern is used to combine the results of individual but related messages so that they can be processed as a whole. The Scatter- Gather pattern is used to coordinate the flow when receiving messages from multiple recipients.

Essentially, the publisher sends a message with one or more properties that describe content to a central point. The messaging system then sends the message on to one or more subscribers. This is an asynchronous messaging pattern that is more scalable than a point-to- point architecture because the message publishers only need to send a message; it’s up to the messaging system to deliver this message correctly. In BizTalk the published messages are stored in a Iaoo]ca>kt database in SQL Server. A message in BizTalk consists of a message context and one or more message body parts. The message context contains one or more

“promoted” properties that are also stored along with the message in the Iaoo]ca>kt. These properties are stored in the context and used by the messaging system to publish the message to one or more subscribers.

Figure 8-1 gives an overview of the BizTalk publish-and- subscribe mechanism: a message is received and then transformed into an end- system format, which is then sent to this system

![Image 57](index-264_1.png)

![Image 58](index-264_2.jpg)

![Image 59](index-264_3.png)

![Image 60](index-264_4.png)

![Image 61](index-264_5.png)

![Image 62](index-264_6.jpg)

![Image 63](index-264_7.png)

![Image 64](index-264_8.png)

![Image 65](index-264_9.png)

![Image 66](index-264_10.jpg)

![Image 67](index-264_11.png)

![Image 68](index-264_12.png)

**260**

C H A P T E R 8 N U S I N G A D O . N E T D A T A S E R V I C E S W I T H B I Z T A L K

for processing. The orchestration contains three shapes: logical receive, transformation, and send. Following is a more detailed walkthrough of the processing of a message in BizTalk: **1.** Message A is received by a receive port from one of the many adapters that come with BizTalk such as FILE, FTP, and so forth.

**2.** Message A runs through a pipeline process that decodes, disassembles, and validates the message. While it runs through the pipeline, the message context is populated with a number of promoted properties from the adapter, port, and the message itself.

**3.** Message A is saved into the BizTalk Iaoo]ca>kt database.

**4.** A publish/subscribe polling event takes place and sends Message A to an orchestration that has a subscription based upon its message type.

**5.** The orchestration receives Message A through a logical receive port and transforms it into Message B.

**6.** The newly transformed Message B is sent to a logical send port within the orchestration.

**7.** The Message B is saved back into the BizTalk Iaoo]ca>kt database.

**8.** A publish/subscribe polling event takes place and sends Message B to a send port pipeline process.

**9.** Message B runs through a send pipeline process before it is sent it to the physical adapter endpoint such as FILE, FTP, and so forth.

Receive Port

Orchestration

Send Port Group

Receive Location

Send Port

(File)

(SOAP)

Receive Location

Send Port

(SOAP)

(File)

Subscriptions

Send Port

(SOAP)

MessageBox

**Figure 8-1.** *Overview of BizTalk process*

![Image 69](index-265_1.jpg)

C H A P T E R 8 N U S I N G A D O . N E T D A T A S E R V I C E S W I T H B I Z T A L K

**261**

**Message Standards**

A **messaging standard** is something that has been created by a worldwide body. The aim of most messaging standards is to solve an issue or increase productivity, or for regulatory purposes.

There are many standards bodies around the world that discuss and agree on new standards for a particular sector. An example of one of these standards is the Electronic Data Interchange (EDI) format, which is used by retail and healthcare industries.

An extensive array of messaging standards are supported by BizTalk across multiple industrial sectors. This is achieved with BizTalk support for both flat file parsing and XML processing.

Even in the world of web standards, many large companies are still using 20-year- old messaging standards:

s **RosettaNet**: Standard for high- end technical manufacturing s **CIDX**: Standard for the chemical industry

s **EDI**: Standard for supply chains, manufacturing, and so forth s **HIPAA**: Standard for the U.S. healthcare industry (a subset of EDI) s **SWIFT**: Standard for financial messaging

**Transformations (Mapping)**

The extensive support for messaging standards usually means that there are going to be mapping requirements between these standards and other systems. For example, a supply could send a message that states that your product type is Apples but your end system calls this product Pears. Another transformation could be to summarize the input message before it is sent to the end system, for example, “Add all the order amounts together and send this as one amount to the end system.”

The BizTalk Mapper is a visual tool that runs inside Visual Studio and is used to create and edit maps to transform messages from one format to another. This is achieved with a collection of functoids that can be dragged onto the design surface and connected together with the source and destination schemas. Functoids exist for string manipulation, looking up values from a database, math functions, and so on. Behind the scenes BizTalk stores maps as Extensible Stylesheet Language Transformations (XSLT) style sheets. In the context of ADO.NET

Data Services, we may want to create a map between an input message that will provide values to an Atom message that is then sent to a data service. Figure 8-2 illustrates a simple map that uses a string manipulation functoid to combine the first and last name into a Name field in an output message.

**Figure 8-2.** *BizTalk Mapper example*

**262**

C H A P T E R 8 N U S I N G A D O . N E T D A T A S E R V I C E S W I T H B I Z T A L K

**Pipelines**

BizTalk works mainly with the XML document format. To take advantage of the BizTalk XML

processing features, pipelines are used to convert messages from their native format into XML.

Pipelines do this through a number of logical stages that decode, disassemble, and validate a message. Essentially pipelines clean up and retrieve key parts of the message before it is processed by an orchestration.

**Orchestrations**

The orchestration design surface is a visual tool that is used to bind business processes together.

An orchestration looks like a flowchart and has similar features to Windows Workflow. Following is an overview of the steps to create an orchestration, with a detailed discussion to follow: **1.** Define schemas to describe the format of the messages.

**2.** Add shapes to represent the business process.

**3.** Create transformations between the formats of the messages.

**4.** Define the ports through which the messages are sent and received.

**5.** Bind the send and receive shapes to the ports.

**6.** Add the physical endpoints in BizTalk Administration Console.

The first step to create an orchestration is for the developer to identify the messages or schemas that are used in the business process. Messages are defined in BizTalk as XSD schemas. The BizTalk Editor tool is provided to create these schemas. If the process is interacting with an LOB or a web service, a number of BizTalk tools can automatically generate these schemas. Schemas often map to business entities such as Employee, Customer, Supplier, Company, and Sales.

The next step is for the developer to use the BizTalk Editor to mark properties in the schema that are useful in the business process (e.g., an order amount or a company number).

These properties can then be used to make decisions on the path that the message must take in the business process, that is, if an order is for a certain supplier, update SAP. Additionally, properties can be used by the messaging engine to decide the orchestration that must be activated. For example, there could be a specific process for a company such as Wal- Mart that is completely different from processes for other suppliers. Instead of creating a number of decision shapes in one orchestration, a promoted property can be set in the orchestration, which is then used by the message engine to route the message to that process. Once the schemas and promoted properties have been defined, the developer then essentially drags shapes from the toolbox onto a design surface, which creates the business flow. There are shapes for decision, parallel action, custom code- behind expression, message construction, transaction scope, delay, termination, suspend, and send and receive ports. An example of a business process could be a message that is received from an endpoint such as the file system and then transformed to another message format, which is then sent on to a system to update.

This would require three shapes, receive, send, and transformation, and also two logical ports that would need to be bound to the receive and send shapes.

![Image 70](index-267_1.jpg)

C H A P T E R 8 N U S I N G A D O . N E T D A T A S E R V I C E S W I T H B I Z T A L K

**263**

Finally, an orchestration also has the ability to span over time for a long running transaction. An example of this could be an order process that contains a manual process. If the manual process takes a day before completing, the orchestration would dehydrate (serialize to the Iaoo]ca>kt database) and then rehydrate (deserialize from the Iaoo]ca>kt database) and carry on with the process once the manual process is complete. This is achieved with correlation tokens that are created when a message is sent to the manual process. When the process is complete and a message is sent back, the BizTalk engine that will check the message for the correlation token, which then rehydrates the orchestration business process. For example, a correlation token could be simply an order number from the message. Figure 8-3 illustrates a typical orchestration that has a decision shape that determines whether an order needs approval before updating an end system.

**Figure 8-3.** *Order orchestration overview*

**Adapters**

BizTalk Server 2006 R2 comes with a number of adapters that come in two flavors, messaging protocol or system interface. Each adapter is either installed out of the box with BizTalk Server or has a separate MSI install. If there isn’t an adapter available for a particular system or protocol, developers can create their own adapters by using the SDK. Table 8-1 lists a subset of some of the most useful adapters. A complete list of adapters can be found at dppl6++sss*

ie_nkokbp*_ki+^evp]hg+aj+qo+]`]lpano)ej_hqà`*]opx.

**264**

C H A P T E R 8 N U S I N G A D O . N E T D A T A S E R V I C E S W I T H B I Z T A L K

**Table 8-1.** *Subset of BizTalk Adapters*

**Source**

**Description**

BizTalk Adapter Pack 1.0

Includes adapters for SAP, Siebel eBusiness applications, and Oracle databases, and the WCF LOB Adapter SDK. This adapter pack is included with BizTalk Server 2006 R2 licenses as of March 1, 2008.

SAP, PeopleSoft, JD

Enables exchange of business function messages between BizTalk Edwards, Siebel

Server and LOB systems.

IBM DB2

Enables reading and writing information from and to IBM mainframe DB2.

FILE

Enables reading from and writing to files in the Microsoft Windows file system.

FTP

Enables exchange of files between BizTalk Server and FTP servers.

HTTP

Enables sending and receiving information by using HTTP.

SOAP

Enables sending and receiving messages by using SOAP over HTTP.

SQL

Enables reading and writing information from and to a Microsoft SQL

Server database.

WCF

Includes seven adapters and wizards that enable easy communication to and from BizTalk Server and web services- based applications via WCF.

Windows SharePoint

Enables the exchange of XML and binary messages between BizTalk Services

Server and SharePoint document libraries.

**Configuring Your Environment**

Two versions of BizTalk are available at the time of writing: BizTalk 2006 R2 and BizTalk 2009.

Both versions share the same messaging engine and features that have been discussed. BizTalk 2006 supports Visual Studio 2005 and BizTalk 2009 supports Visual Studio 2008\. Therefore, we have included two sections that discuss configuring your BizTalk environment. All exercises that are provided will work in both Visual Studio 2005 and Visual Studio 2008.

**BizTalk 2006 R2**

There are a few guides on MSDN (such as the one at dppl6++iòj*ie_nkokbp*_ki+aj)qo+

he^n]nu+]]133/12*]opx) on how to set up BizTalk 2006 R2\. The main issue that you will have installing the development environment is that BizTalk Server 2006 R2 is only supported in Visual Studio 2005\. This causes an issue because ADO.NET Data Services requires Visual Studio 2008\. In a production environment this won’t matter, because the development tools aren’t required, but this doesn’t help if you’re developing on a single machine. Unfortunately, unless Microsoft creates a service pack that allows the support of Visual Studio 2008, you will need to install Visual Studio 2005\. Additionally, BizTalk is a huge product, and we don’t require all the features here. If you want to install all the features of BizTalk, please go to the MSDN

article via the link provided and use those setup instructions; otherwise, now follows a simple exercise to set up only the required features of BizTalk on your Windows 2003 R2 environment.

Here’s a short list of the additional software required to complete the exercises:

![Image 71](index-269_1.jpg)

C H A P T E R 8 N U S I N G A D O . N E T D A T A S E R V I C E S W I T H B I Z T A L K

**265**

s 6ISUAL3TUDIO30

s 31,3ERVER30$EVELOPER%DITION

s "IZ4ALK3ERVER

s 7#&,/"!DAPTER3$+30

**EXERCISE 8- 1: CONFIGURING YOUR BIZTALK 2006 R2 ENVIRONMENT**

This aim of this exercise is to install BizTalk Server 2006 R2 in your local development environment.

**Installing Visual Studio 2005**

**1.**

Install Visual Studio 2005–required features by running the installation program. Once the Visual Studio Wizard appears, choose the custom installation option and choose Visual C#, Visual Basic, and Visual Web Developer as shown in Figure 8-4\. Finally, click Install to finish.

**Figure 8-4.** *Visual Studio 2005 options*

**2.**

Install Visual Studio SP1.

**3.**

Install SQL Server 2005 using default settings.

**4.**

Install SQL Server 2005 SP2 using default settings.

**Installing BizTalk Server 2006 R2**

**1.**

Install the BizTalk Server 2006 R2 by running the installation program. When you do this, the Installation Wizard will appear. Select the Install Microsoft BizTalk Server 2006 R2 on this computer option and click Next. Choose to perform a custom install, and then select all available features except for Human Workflow Web Service. In the software prerequisites step, choose the Automatically install the redistributable prerequisites from the web option, click next, and finally click Install. This will install BizTalk 2006 and also the following software:

s /FFICE7EB#OMPONENTS

s -ICROSOFT$ATA!CCESS#OMPONENTS-$!# 30

s -ICROSOFT8-,#ORE3ERVICES-38-, 30

**266**

C H A P T E R 8 N U S I N G A D O . N E T D A T A S E R V I C E S W I T H B I Z T A L K

s -38-,

s 31,8-,30

s -ICROSOFT.%4&RAMEWORK

s -ICROSOFT.%4&RAMEWORK

s !$/-$.%4

s !$/-$.%4+"VX%8%

s !$/-$.%4

**2.**

Configure BizTalk 2006 in the Basic Configuration by clicking the Configure BizTalk 2006 link. When the BizTalk Configuration dialog appears, choose Basic Configuration and enter a username and password for an account. Make sure that the user is a member of the local administrators group. Once you have done this, click Next and ignore any security warnings.

BizTalk is now set up and configured.

**BizTalk 2009**

BizTalk 2009 can be run on the following operating systems: Windows 2003, Windows 2008, Windows XP with Service Pack 3, and Windows Vista with Service Pack 1\. Once these have been installed, to configure BizTalk 2009 for a development environment you first need to install the following software prerequisites: Visual Studio 2008 SP1, SQL Server 2008, and BizTalk Server 2009.

**BizTalk and ADO.NET Data Services**

Now that you have installed BizTalk and gotten a brief overview of some of its features, the next topic to discuss is how to consume a data service within BizTalk. The logical starting point is that you first need to establish a way of communicating with the data service. Out-of-the-box adapters provided with BizTalk can be used to communicate with disparate systems such as data services. To get the most out of the enterprise functionality and flexibility of BizTalk, the key functional points that need to be met when consuming a data service are as follows: s 3PECIFICATIONOF(440'%40540/34AND$%,%4%OPERATIONSAGAINSTTHEDATASER-vice needs to be allowed.

s 4HEDATASERVICENEEDSTOAPPEARASAFLEXIBLE"IZ4ALKENDPOINTTHATCANBERECONFIG-ured by system administrators.

s #ONFIGURATIONOFTHEDATAREPRESENTATIONFORMATS!TOMAND*3/.NEEDSTOBEALLOWED

**Review List of BizTalk Adapters**

Let’s start by reviewing the list of adapters that come with BizTalk to see whether any meet these requirements. To do this, you need to open up the BizTalk Administration Console and expand the list of adapters, using the following steps:

![Image 72](index-271_1.jpg)

C H A P T E R 8 N U S I N G A D O . N E T D A T A S E R V I C E S W I T H B I Z T A L K

**267**

**1.** Open up the BizTalk Administration Console by selecting Start ¢ All Programs ¢

Microsoft BizTalk Server 2006 ¢ BizTalk Server Administration.

**2.** Expand the BizTalk Server 2006 Administration node.

**3.** Expand the Platform Setting node.

**4.** Expand the Adapters node to display the list of available BizTalk adapters as shown in Figure 8-5.

**Figure 8-5.** *BizTalk registered adapters*

From the list shown in Figure 8-5, the HTTP adapter appears to be the obvious choice, because you can simply point the HTTP adapter to the data service URL and then start communicating over HTTP. Let’s review the HTTP adapter’s options by creating a new BizTalk application called BizTalkWithDS with a send/receive port using the following steps: **1.** Open up the BizTalk Administration MMC Console by selecting Start ¢ All Programs ¢

Microsoft BizTalk Server 2006 ¢ BizTalk Server Administration.

**2.** Create a dummy application in BizTalk by right- clicking the Applications node in the BizTalk Administration Console and selecting Create ¢ New Application. In the Application Properties dialog, name the application BizTalkWithDS.

**3.** Navigate to the new BizTalk BizTalkWithDS application by expanding the Applications node and navigating to BizTalkWithDS.

![Image 73](index-272_1.jpg)

**268**

C H A P T E R 8 N U S I N G A D O . N E T D A T A S E R V I C E S W I T H B I Z T A L K

**4.** Create a new send/receive port in the BizTalkWithDS BizTalk application by right-clicking the Send Ports node and selecting New ¢ Static Solicit- Response.

**5.** In the Send Port Properties dialog, name this port DataServicesSendPort and select HTTP in the Type drop- down.

**6.** Click the Configure button next to the Type of Adapter drop- down to configure its properties as shown in Figure 8-6.

**7.** Enter dppl6++hk_]hdkop+Jknpdsej`@]p]Oanre_a*or_+?qopkiano$#=HBGE#% in the Destination URL text field, and then click OK to save these properties.

**8.** Click OK to save the new send/receive port.

**Figure 8-6.** *HTTP adapter options*

Although the HTTP adapter allows communication over the HTTP protocol by default, this communication always uses the HTTP POST operation. If you review the HTTP adapter properties shown in Figure 8-6, there is nowhere to change this default behavior, which means that you cannot use this adapter.

The other BizTalk adapters in the list are used for different protocols such as FILE, FTP, and so forth and can’t be used for HTTP communication. The only other adapters that could be used are the collection of BizTalk WCF adapters, the reasoning being that WCF allows multiple transports.

The WCF adapters are made up of adapters that represent WCF predefined bindings—

_qopki>ejèjc, ^]oe_Dppl>ejèjc, SODppl>ejèjc, JapP?L>ejèjc, JapJ]iaLela>ejèjc, and JapIOIM>ejèjc. You are not interested in communicating with your service in anything other

![Image 74](index-273_1.jpg)

C H A P T E R 8 N U S I N G A D O . N E T D A T A S E R V I C E S W I T H B I Z T A L K

**269**

than HTTP, so you can ignore the non- HTTP WCF adapters and just focus on the HTTP adapters that are based upon the ^]oe_Dppl>ejèjc, SODppl>ejèjc, and ?qopki>ejèjc bindings.

First look at the >]oe_Dppl>ejèjc WCF- BasicHTTP adapter; this provides support for the ASMX- based web services and other services that conform to the WS- I Basic Profile 1.1

and are transported over HTTP or HTTPS. This sounds perfect; however, you need to make sure that you can specify a different HTTP operation. To see whether the ^]oe_Dppl>ejèjc WCF- BasicHTTP adapter fits the bill, switch the send/receive port to this adapter by selecting WCF- BasicHTTP adapter in the Type drop- down in the Send Port Properties dialog. This will present you with new set of adapter options as shown in Figure 8-7.

**Figure 8-7.** *WCF- BasicHTTP adapter options* If you tab through the settings for the adapter, you will notice there are more configuration options than the traditional HTTP adapter, such as being able to set the text encoding and the identity of the call. However, you still have a similar problem to the basic HTTP

adapter in that there is nowhere to set a different HTTP operation. If you switch your port to the SODppl>ejèjc WCF- WSHTTP adapter by changing the transport type property to WCF- WSHTTP in the Send Port Properties dialog, you will notice that this adapter also has the

**270**

C H A P T E R 8 N U S I N G A D O . N E T D A T A S E R V I C E S W I T H B I Z T A L K

same problem in that it doesn’t allow customizations. This leaves you with the _qopki>ejèjc WCF- Custom adapter, which allows you to extend the standard ^]oe_Dppl>ejèjc to provide the additional properties that you need. We will show you how to configure this in the next section.

**WCF CUSTOM BINDING**

The _qopki>ejèjc binding option can be used when none of the system- provided bindings meets the requirements of the service. It is essentially a container that you can use to fill with binding elements. Each of the binding elements that are added represents a processing step for sending and receiving messages, and at runtime these binding elements create the channels and listeners necessary. The binding elements can be built from a set of system- provided binding elements or can include user- defined custom binding elements. Three types of binding elements are available: protocol, encoding, and transport.

The execution of these binding elements occurs in a predefined order from protocol (optional), encoding, and finally transport.

**Configuring the WCF- Custom Adapter**

Review the options for the _qopki>ejèjc by again changing your send/receive port to use the WCF- Custom adapter and then clicking the Configure button, which will show the WCF- Custom Transport Properties dialog, as you can see in Figure 8-8.

If you now click the Binding tab, you are presented with a list of registered binding types from the Binding Type drop- down as highlighted in Figure 8-8\. These bindings are held in the i]_deja*_kjbec file, which is located in the .NET configuration folder. To view the list of the registered binding types, open the i]_deja*_kjbec file in !sejèn!XIe_nkokbp*JAPXBn]iaskngX

r.*,*1,3.3X?KJBEC and locate 8^ejèjcAtpajoekjo: within the 8ouopai*oanre_aIkàh: tag.

You need to select the _qopki>ejèjc type from this list. To allow BizTalk to call data services, you require the ^]oe_Dppl>ejèjc elements that will provide you with the standard communication over HTTP. When you first select the _qopki>ejèjc option, you are given by default the ^]oe_Dppl>ejèjc elements, which are the patpIaoo]caAj_kèjc (encoding) element with the Na]ànMqkp]o subelement, and the dpplPn]jolknp (transport) binding element.

To enable these elements to work over data services, you need to configure these to the following settings:

s patpIaoo]caAj_kèjc

s iaoo]caRanoekj: Jkja

s dpplPn]jolknp

s i]t>qbbanOeva: 211/2,,,

s i]t>qbbanLkkhOeva: 211/2,,,

s i]tNa_aeraÌaoo]ca: 211/2,,,

![Image 75](index-275_1.jpg)

C H A P T E R 8 N U S I N G A D O . N E T D A T A S E R V I C E S W I T H B I Z T A L K

**271**

**Figure 8-8.** *Binding tab of the WCF- Custom Transport Properties dialog* The reason for changing these elements is because the patpIaoo]caAj_kèjc element will use SOAP to stamp message versions. This will cause an issue, as clients will then expect a SOAP- based message to be returned from your endpoint, though in this case you just want the raw HTTP response. In addition to changing the patpIaoo]caAj_kèjc, you also modify the dpplPn]jolknp element to increase maximum sizes that can be processed by the port; this is so it will allow larger Atom messages to flow through. Therefore, you increase the i]t>qbbanOeva, i]t>qbbanLkkhOeva, and i]tNa_aeraÌaoo]ca properties by a factor of 10.

Now that you can communicate over HTTP, you need to be able to specify the HTTP

operation based upon the type of request. To do this you need to intercept the message on the client (BizTalk Server) before it is sent and change the HTTP operation. This is achieved in WCF by implementing a client message inspector behavior that is executed in the WCF channel stack. To do this, you will need to implement a WCF endpoint behavior.

**WCF BEHAVIORS**

A **behavior** is a special type of class that extends runtime behavior during the service host/channel factor initialization process. Four types of behaviors are provided in WCF: service, endpoint, contract, and operation. Each of these types allows behaviors to be applied at different scopes: service, endpoint, contract, and operation.

**272**

C H A P T E R 8 N U S I N G A D O . N E T D A T A S E R V I C E S W I T H B I Z T A L K

The WCF endpoint behavior can be added to the WCF channel stack at runtime with code or added manually to the channel’s XML configuration. If you add the behavior at runtime, there is no way for a user to configure different properties. To allow users the ability to change your behavior’s properties at design time, you need to add the new behavior to the i]_deja*

_kjbec file in the 8^ad]rekno: section within the 8ouopai*oanre_aIkàh: tag. You also need to create the design- time properties, which is achieved by creating a class that inherits from the Ouopai*Ikàh*?kjbecqn]pekj*>ad]reknAtpajoekjAhaiajp.

To summarize, your behavior will consist of three classes.

s **BehaviorExtensionElement**: This class is inherited from the Ouopai*Ikàh*

?kjbecqn]pekj*>ad]reknAtpajoekjAhaiajp.

s **HttpVerbBehavior**: This class will implement the EAj`lkejp>ad]rekn interface.

s **VerbMessageInspector**: This class will implement the E?heajpIaoo]caEjola_pkn interface.

The following exercise provides instructions to create the WCF endpoint behavior and to supply the ability to surface it to the BizTalk custom adapter.

**EXERCISE 8- 2: CREATING CUSTOM WCF BINDING BEHAVIOR**

This aim of this exercise is to create a WCF custom behavior that will execute before messages are sent from BizTalk.

This exercise is broken down into sections for creating the C# project, implementing the classes, and registering the behavior in the global assembly cache (GAC) and the i]_deja*_kjbec file.

The exercises in this chapter can be found with the code supplied with this book (which you can download from dppl6++sss*]lnaoo*_ki+^kkg+okqn_a_kà) located in the >evP]hgOkhqpekjo folder.

**Creating the HTTP Behavior C# Class Project**

**1.**

In Visual Studio 2008, create a new C# ASP.NET class project by selecting File ¢ New ¢ Project. Select the Class Library Visual Studio project template and enter **Apress.Data.Services.BizTalk.HttpVerbBehavior** as the project name.

**2.**

Right-click the project and selecting Add Reference. Add the following assembly references: s Ouopai*_kjbecqn]pekj

s Ouopai*Nqjpeia*Oane]hev]pekj

s Ouopai*Oanre_aIkàh

**3.**

Delete ?h]oo-*_o.

**Implementing the Behavior Extension Element**

The key feature of our behavior will be the ability to specify an HTTP verb and content type that you require on the message; these properties are specified in the >ad]reknAtpajoekjAhaiajp and decorated with a W?kjbecqn]pekjLnklanpuY attribute as shown a little later in Listing 8-2\. When the behavior is first executed by WCF, it will call the ?na]pa>ad]rekn$% method that will send these configuration properties to the EAj`Lkejp>ad]rekn implementation. The >ad]reknPula property is used by the WCF channel to initialize our implementation of the EAj`Lkejp>ad]rekn.

C H A P T E R 8 N U S I N G A D O . N E T D A T A S E R V I C E S W I T H B I Z T A L K

**273**

**1.**

Create a new class for the HttpVerbBehavior project by right- clicking the project and selecting Add ¢ New Item. From the Add New Item dialog choose the class project template and enter the name **Code.cs**.

**2.**

To implement the functionality that you require, you need to reference six Ouopai*Oanre_aIkàh*& assemblies. Copy the structure shown in Listing 8-1.

**Listing 8-1.** *Class Structure*

qoejcOuopai7

qoejcOuopai*?khha_pekjo*Cajane_7

qoejcOuopai*Hejm7

qoejcOuopai*Patp7

qoejcOuopai*Oanre_aIkàh*@ao_nelpekj7

qoejcOuopai*Oanre_aIkàh*?d]jjaho7

qoejcOuopai*Oanre_aIkàh*@eol]p_dan7

qoejcOuopai*Oanre_aIkàh7

qoejcOuopai*Oanre_aIkàh*?kjbecqn]pekj7

qoejcOuopai*?kjbecqn]pekj7

qoejcOuopai*Jap7

j]iaol]_a=lnaoo*@]p]*Oanre_ao*>evP]hg*DpplRan^>ad]rekn w

y

**3.**

Add the implementation of the behavior extension element by entering the code in Listing 8-2 in between the namespace =lnaoo*@]p]*Oanre_ao*>evP]hg*DpplRan^>ad]rekn brackets.

**Listing 8-2.** *Behavior Extension Element*

lq^he__h]ooDpplRan^Ahaiajp6>ad]reknAtpajoekjAhaiajp

w

lq^he_kranneàPula>ad]reknPula

w

capwnapqnjpulakb$DpplRan^>ad]rekn%7y

y

lnkpa_pàkranneàk^fa_p?na]pa>ad]rekn$%

w

napqnjjasDpplRan^>ad]rekn$pdeo*Ran^(pdeo*?kjpajpPula%7

y

?kjbecqn]pekjLnklanpu?khha_pekj[lnklanpeao7

W?kjbecqn]pekjLnklanpu$ran^%Y

lq^he_opnejcRan^

w

capwnapqnj$opnejc%^]oaWran^Y7y

oapw^]oaWran^Y9r]hqa7y

y

**274**

C H A P T E R 8 N U S I N G A D O . N E T D A T A S E R V I C E S W I T H B I Z T A L K

W?kjbecqn]pekjLnklanpu$_kjpajpPula%Y

lq^he_opnejc?kjpajpPula

w

capwnapqnj$opnejc%^]oaW_kjpajpPulaY7y

oapw^]oaW_kjpajpPulaY9r]hqa7y

y

lnkpa_pàkranneà?kjbecqn]pekjLnklanpu?khha_pekjLnklanpeao

w

cap

w

eb$pdeo*[lnklanpeao99jqhh%

w

?kjbecqn]pekjLnklanpu?khha_pekj_kjbecLnklanpeao9jas

?kjbecqn]pekjLnklanpu?khha_pekj$%7

_kjbecLnklanpeao*=``$jas?kjbecqn]pekjLnklanpu$ran^(

pulakb$opnejc%(jqhh(jqhh(jqhh(

?kjbecqn]pekjLnklanpuKlpekjo*Jkja%%7

_kjbecLnklanpeao*=``$jas?kjbecqn]pekjLnklanpu

$_kjpajpPula(pulakb$opnejc%(jqhh(jqhh(

jqhh(?kjbecqn]pekjLnklanpuKlpekjo*Jkja%%7

pdeo*[lnklanpeao9_kjbecLnklanpeao7

y

napqnjpdeo*[lnklanpeao7

y

y

y

**Implementing the IEndPointBehavior Interface**

The EAj`lkejp>ad]rekn interface contains four standard methods: =``>ejèjcL]n]iapano$%,

=llhu?heajp>ad]rekn$%, =llhu@eol]p_d>ad]rekn$%, and R]hè]pa$%. You are only concerned with the implementation of the =llhu?heajp>ad]rekn$% method, as the other three methods do not need to be implemented for WCF endpoint behaviors. The =llhu?heajp>ad]rekn$% method will add the implementation of the E?heajpIaoo]caEjola_pkn (Ran^Iaoo]caEjola_pkn) to the collection of behaviors that will be executed by the WCF channel

**1.**

Add the implementation of the EAj`Lkejp>ad]rekn interface by entering the code in Listing 8-3 in between the namespace =lnaoo*@]p]*Oanre_ao*>evP]hg*DpplRan^>ad]rekn brackets.

**Listing 8-3.** *Applying Client Behaviors in the IEndpointBehavior Interface* lq^he__h]ooDpplRan^>ad]rekn6EAj`lkejp>ad]rekn

w

lq^he_DpplRan^>ad]rekn$opnejcran^(opnejc_kjpajpPula%

w

pdeo*[ran^9ran^7

pdeo*[_kjpajpPula9_kjpajpPula7

C H A P T E R 8 N U S I N G A D O . N E T D A T A S E R V I C E S W I T H B I Z T A L K

**275**

y

opnejc[ran^7

opnejc[_kjpajpPula7

nacekjEAj`lkejp>ad]reknIai^ano

lq^he_rkè=``>ejèjcL]n]iapano$Oanre_aAj`lkejpaj`lkejp(

Ouopai*Oanre_aIkàh*?d]jjaho*>ejèjcL]n]iapan?khha_pekj

^ejèjcL]n]iapano%

w

y

lq^he_rkè=llhu?heajp>ad]rekn$Oanre_aAj`lkejpaj`lkejp(

Ouopai*Oanre_aIkàh*@eol]p_dan*?heajpNqjpeia_heajpNqjpeia%

w

_heajpNqjpeia*Iaoo]caEjola_pkno*=``$jas

Ran^Iaoo]caEjola_pkn$pdeo*[ran^(pdeo*[_kjpajpPula%%7

y

lq^he_rkè=llhu@eol]p_d>ad]rekn$Oanre_aAj`lkejpaj`lkejp(

Ouopai*Oanre_aIkàh*@eol]p_dan*Aj`lkejp@eol]p_dan

aj`lkejp@eol]p_dan%

w

y

lq^he_rkèR]hè]pa$Oanre_aAj`lkejpaj`lkejp%

w

y

aj`nacekj

y

**Implementing the IClientMessageInspector Interface**

The final, and most important, piece is the implementation of the client message inspector interface. The inspector interface contains two methods, =bpanNa_aeraNalhu$% and >abknaOaj`Namqaop$%. You are only concerned with modifying the message before you send the request, so you don’t need to provide an implementation of the

=bpanNa_aeraNalhu$% method. You want to add two properties to the collection DpplNamqaopIaoo]caLnklanpu: these are the ?kjpajpPula and the Iapdk`. You always need to set the ?kjpajpPula for anything other than an HTTP GET because this is a requirement for data services. Also, if the original method is an HTTP GET, by default you want to suppress the HTTP request message body so that you pass only the HTTP URL to the data service.

**1.**

Add the implementation of the E?heajpIaoo]caEjola_pkn interface by entering the code in Listing 8-4

and in between the namespace =lnaoo*@]p]*Oanre_ao*>evP]hg*DpplRan^>ad]rekn brackets.

**Listing 8-4.** *Client Message Inspector*

lq^he__h]ooRan^Iaoo]caEjola_pkn6E?heajpIaoo]caEjola_pkn

w

**276**

C H A P T E R 8 N U S I N G A D O . N E T D A T A S E R V I C E S W I T H B I Z T A L K

lq^he_Ran^Iaoo]caEjola_pkn$opnejcran^(opnejc_kjpajpPula%

w

pdeo*[ran^9ran^7

pdeo*[_kjpajpPula9_kjpajpPula7

y

opnejc[ran^7

opnejc[_kjpajpPula7

lq^he_rkè=bpanNa_aeraNalhu$nab

Ouopai*Oanre_aIkàh*?d]jjaho*Iaoo]canalhu(

K^fa_p_knnah]pekjOp]pa%

w

y

lq^he_k^fa_p>abknaOaj`Namqaop$nab

Ouopai*Oanre_aIkàh*?d]jjaho*Iaoo]canamqaop(

E?heajp?d]jjah_d]jjah%

w

++CappdaDPPLNamqaopIaoo]caLnklanpubnkipdanamqaop

DpplNamqaopIaoo]caLnklanpuil9jqhh7

Eb$namqaop*Lnklanpeao*?kjp]ejoGau

$DpplNamqaopIaoo]caLnklanpu*J]ia%%

w

il9$DpplNamqaopIaoo]caLnklanpu%namqaop*

LnklanpeaoWDpplNamqaopIaoo]caLnklanpu*J]iaY7

y

ahoa

w

il9jasDpplNamqaopIaoo]caLnklanpu$%7

namqaop*Lnklanpeao*=``$DpplNamqaopIaoo]caLnklanpu*J]ia

(il%7

y

il*Iapdk`9pdeo*[ran^7

++Oappda_kjpajpPulapkàb]qhp=PKIbkni]p

eb$Opnejc*EoJqhhKnAilpu$pdeo*[_kjpajpPula%%

w

pdeo*[_kjpajpPula9]llhe_]pekj+]pki'tih7

y

++Oappda?kjpajpPula

il9$DpplNamqaopIaoo]caLnklanpu%namqaop*

LnklanpeaoWDpplNamqaopIaoo]caLnklanpu*J]iaY7

il*Da]àno*=``$DpplNaolkjoaDa]àn*?kjpajpPula([_kjpajpPula%7

C H A P T E R 8 N U S I N G A D O . N E T D A T A S E R V I C E S W I T H B I Z T A L K

**277**

++EbpdaiapdkèoCAPpdajoqllnaoopdaajpepu^kù

eb$il*Iapdk`99CAP%

w

il*OqllnaooAjpepu>kù9pnqa7

Iaoo]caioc9

Iaoo]ca*?na]paIaoo]ca$Iaoo]caRanoekj*Jkja(&%7

ioc*Lnklanpeao*=``$DpplNamqaopIaoo]caLnklanpu*J]ia(il%7

namqaop9ioc7

y

napqnjjqhh7

y

y

**Registering the Assembly in the Global Assembly Cache**

The final part is to register the behavior in the i]_deja*_kjbec file and put the assembly in the GAC, the reason for the latter being that it allows BizTalk to access the assembly.

**1.**

Sign the project assembly by right- clicking the HttpVerbBehavior project and selecting Properties. Now click the Signing tab. Check the Sign the Assembly option and choose <New> from the drop- down. In the Create 3TRONG.AME+EYDIALOGSPECIFY"IZ4ALK3OLUTIONSASTHENAMEANDUNCHECKTHE0ROTECTMYKEYWITHA5SER

name and Password option.

**2.**

Now click the Build Events tab in the Project Properties dialog. In the Post- build event command- line field, enter the following. This will register the assembly in the GAC after you build the project.

a_dkEjop]hhejc $Kqp@en% $P]ncapBehaJ]ia%ejpkpdaC=?***

**3.**

Recompile the project by right- clicking the project and selecting Build.

**4.**

Now open up the GAC by selecting Start ¢ Run and typing **assembly** in the text field. Locate the =lnaoo*

@]p]*Oanre_ao*>evP]hg*DpplRan^>ad]rekn assembly, right- click it, and select Properties. You need to copy the public key token by highlighting the text, right- clicking, and selecting Copy.

**5.**

Find the i]_deja*_kjbec file by opening Windows Explorer and navigating to !sejèn!XIe_nkokbp*JAPX

Bn]iaskngXr.*,*1,3.3X?KJBECXi]_deja*_kjbec. Open this file and locate 8^ejèjcAtpajoekjo: within the 8ouopai*oanre_aIkàh: tag. The configuration is shown in Listing 8-5\. The Lq^he_GauPkgaj property needs to be overwritten with the public key token copied from the previous step.

**Listing 8-5.** *Machine.config Update*

8]``j]ia9dpplRan^>ad]reknpula9=lnaoo*@]p]*Oanre_a£

o*>evP]hg*DpplRan^>ad]rek£

n*DpplRan^Ahaiajp(=lnaoo*@]p]*Oanre_ao*>evP]hg*£

DpplRan^>ad]rekn(Ranoekj9-*,*,*,(?qhpqna9jaqpn£

]h(Lq^he_GauPkgaj9 ***.aà5104_/4,3-],*** +:

![Image 76](index-282_1.jpg)

**278**

C H A P T E R 8 N U S I N G A D O . N E T D A T A S E R V I C E S W I T H B I Z T A L K

The behavior extension is now ready to be added to the BizTalk send/receive port created earlier. Reopen the send/receive port and navigate to the Behavior tab of the WCF- Custom Transport Properties dialog. To add the new extension, right- click EAj`lkejp>ad]rekn and select Add Extension. Highlight the new behavior you created earlier from the list as shown in Figure 8-9 and click OK.

**Figure 8-9.** *Specifing the custom behavior*

The behavior element properties can now be entered; for the purpose of this demon-STRATIONSETTHE(440VERBAS'%4ANDLEAVETHECONTENTTYPEBLANKBYDEFAULTTHISWILLBE

the Atom format). To complete the configuration, you must enter the endpoint (address 52) INTHE'ENERALTABOFTHE7#&#USTOM4RANSPORT0ROPERTIESDIALOGdppl6++hk_]hdkop+

Jknpdsej`@]p]Oanre_a*or_+?qopkiano$#=HBGE#%, which will retrieve the ALFKI customer from the Northwind data service that you created in earlier chapters. Save the send port settings and close the Send Port Properties dialog.

You now need a way of testing the send/receive port. In older versions of BizTalk, you couldn’t call a send/receive port directly without creating an orchestration. This is because the port uses the Iaoo]ca>kt to send requests and receive responses using port subscription tokens, which only orchestrations had the capability to subscribe to. In BizTalk 2006 R2 and onward, this architecture has changed so that you can create a WCF Net TCP send/receive port that will use a content- based routing filter (the subscription) on the send port to receive the response from the send/receive port. An illustration of how to execute the port is shown in Figure 8-10.

C H A P T E R 8 N U S I N G A D O . N E T D A T A S E R V I C E S W I T H B I Z T A L K

**279**

Client Application

TCP

TCP Receive/Send

BizTalk Port

Content

HTTP Verb = HTTP GET

BizTalk

Based Routing

ContentType = atom/xml

MessageBox

WCF customBinding

ADO.NET Data Services

BizTalk Port

Send/Receive

Atom Format HTTP

Response

**Figure 8-10.** *Executing a data service endpoint using a console application* In the following exercise, based on the illustration shown in Figure 8-10, you will test the port from a client test application. This client application will use the WCF Net TCP send/

receive port to send a request into BizTalk that will activate the WCF _qopki>ejèjc communication with ADO.NET Data Services.

**EXERCISE 8- 3: TESTING THE DATA SERVICE ENDPOINT USING A CONSOLE APPLICATION**

The aim of this exercise is to show how to test the new data service endpoint from a console application. To do this, you need to create a new receive location that uses the WCF Net TCP operation.

The exercises in this chapter can be found with the code supplied with this book (which you can download from dppl6++sss*]lnaoo*_ki+^kkg+okqn_a_kà) located in the >evP]hgOkhqpekjo folder.

**Creating a New WCF Net TCP Port**

**1.**

Navigate to the BizTalkWithDS application in the BizTalk Administration Console.

**2.**

Create a new receive port by right- clicking the Receive Ports node and selecting New ¢ Request Response Receive Port. In the Receive Port Properties dialog, name the port **DataServicesActivation**.

**3.**

Create a new receive location within the Receive Port Properties dialog by clicking Receive Locations **in the left- hand tree and then clicking New in the right- hand pane. Name the receive location **DataServicesActivationLocation**.**

 ****4.**

Configure the receive location by specifying the WCF- NetTCP adapter type from the drop- down and then clicking the Configure button. In the WCF- TCP Transport Properties dialog, enter the endpoint address as **net.tcp://localhost/BizTalkToDataServices**ANDTHENCLICK/+TOSAVETHEPORT

**5.**

Navigate to the receive locations listed in the BizTalkWithDS BizTalk application. Find the new DataServicesActivationLocation that has just been created. Enable the receive location by right- clicking it and selecting Enable. The receive location should now display a green check mark next to it.

![Image 77](index-284_1.jpg)

**280**

C H A P T E R 8 N U S I N G A D O . N E T D A T A S E R V I C E S W I T H B I Z T A L K

**Setting Up a Subscription**

Now you’ll link the new receive port to the data service’s send/receive port. To do this you must add a subscription filter to the DataServicesSendPort send/receive port that you created earlier by following these steps: **1.**

Navigate to the BizTalkWithDS application in the BizTalk Administration Console.

**2.**

Click Send ports and double- click the DataServicesSendPort to display the Send Port Properties dialog. Click the Filters tab on the left- hand side of the dialog.

**3.**

To create the subscription filter, you have to click the arrow on the left- hand side of the grid, which will create a new subscription. Now choose BTS.ReceivePortName from the drop- down list of properties associated with BizTalk Server. Once you have done this, choose == in the Operator drop- down and finally enter the value **DataServicesActivation** into the Value field. The Group By drop- down should be set to And. Your settings should appear as shown in Figure 8-11.

**Figure 8-11.** *Configuring the content- based routing subscription property* **4.**

3AVETHESENDPORTSETTINGSBYCLICKINGTHE/+"UTTON

**5.**

Enlist and start the send port by right- clicking it and selecting Start.

**Creating a Test Console C# Application**

You now need a simple console application that will send a message to the WCF Net TCP channel, which will in turn use the content- based routing filter to route the message to the send/receive port to your WCF service. The WCF Net TCP binding will wait until its timeout for the response to be routed back to it. The console application will

C H A P T E R 8 N U S I N G A D O . N E T D A T A S E R V I C E S W I T H B I Z T A L K

**281**

create the WCF Net TCP channel that will use a generic untyped service contract E>POCajane_, which allows any response to be sent or received. Generic contracts are useful when you want an untyped interface to be exposed to clients, which will be none the wiser that the interface is actually forwarding the request to another endpoint.

**1.**

In Visual Studio 2008, create a new C# ASP.NET class project by selecting File ¢ New ¢ Project. Select the Class Library Visual Studio project template and enter **Apress.Data.Services.BizTalk.BizTalkToDSClient** as the project name.

**2.**

Right-click the project and select Add Reference. Add the following assembly references: s Ouopai*Nqjpeia*Oane]hev]pekj

s Ouopai*Oanre_aIkàh

**3.**

Overwrite the code in Lnkcn]i*_o with the code in Listing 8-6.

**Listing 8-6.** *Test BizTalk Data Services Endpoint Console Application* qoejcOuopai7

qoejcOuopai*?khha_pekjo*Cajane_7

qoejcOuopai*Hejm7

qoejcOuopai*Patp7

qoejcOuopai*Oanre_aIkàh7

qoejcOuopai*Oanre_aIkàh*?d]jjaho7

qoejcOuopai*Tih7

j]iaol]_a>evP]hg?heajp

w

_h]oo>evP]hg?heajp

w

op]pe_rkeÌ]ej$opnejcWY]nco%

w

JapP_l>ejèjc^9jasJapP_l>ejèjc$%7

Aj`lkejp=``naooa]9

jas

Aj`lkejp=``naoo$jap*p_l6++hk_]hdkop+

>evP]hgPk@]p]Oanre_ao%7

?d]jjahB]_pknu8E>POCajane_:_b9

jas?d]jjahB]_pknu8E>POCajane_:$^(a]%7

_b*Klaj$%7

E>POCajane__9_b*?na]pa?d]jjah$%7

Iaoo]caiocPkOaj`9

Iaoo]ca*?na]paIaoo]ca$Iaoo]caRanoekj*@ab]qhp(

&(

PaopIaoo]ca)sehhcapopnellà%7

Iaoo]canaolkjoaIoc9_*Cap$iocPkOaj`%7

TihNa]àntn9naolkjoaIoc*CapNa]àn=p>kù?kjpajpo$%7

tn*IkraPk?kjpajp$%7

?kjokha*SnepaHeja$tn*Na]`KqpanTih$%%7

_b*?hkoa$%7

**282**

C H A P T E R 8 N U S I N G A D O . N E T D A T A S E R V I C E S W I T H B I Z T A L K

?kjokha*Na]`$%7

y

y

WOanre_a?kjpn]_pY

lq^he_ejpanb]_aE>POCajane_

w

WKlan]pekj?kjpn]_p$=_pekj9&(Nalhu=_pekj9&%Y

Iaoo]caCap$Iaoo]caioc%7

y

y

An alternative to compiling this code is to import a predefined BizTalk application that contains all the assemblies and ports that are required. Now follows an exercise to import the BizTalk MSI.

**EXERCISE 8- 4: INSTALLING THE BIZTALK SERVICE APPLICATION**

The aim of this exercise is to install a new application called BizTalkDS, which contains all the functionality that has been discussed in the previous exercises.

**1.**

Import the BizTalk application MSI by opening the BizTalk Administration Console, right- clicking the Applications node, and selecting Import ¢ MSI File. In the Import MSI Wizard, browse to the MSI file location

>evP]hgOkhqpekjoXEjop]hh]pekjoX?]hh]^ha@]p]Oanre_aX>evP]hgSepd@O*ioeANDCLICK/+

in the rest of the wizard’s screens.

**2.**

Notice that a new application called BizTalkDS will appear in the Applications node in the BizTalk Administration Console. Start the application by right- clicking it and selecting Start.

**3.**

Add the behavior extension element binding to i]_deja*_kjbec from by copying the configuration from

>evP]hgOkhqpekjoXEjop]hh]pekjoX?]hh]^ha@]p]Oanre_aX?kjbecBknI]_deja*_kjbec into i]_deja*_kjbec as explained in the preceding walkthrough.

**4.**

Execute the console application >evP]hgPk@O?heajp*ata toRETURNTHE!TOMFEEDFORYOUR!,&+)CUSTOMER

by navigating to >evP]hgOkhqpekjoXEjop]hh]pekjoX?]hh]^ha@]p]Oanre_a and double- clicking

>evP]hgPk@O?heajp*ata.

**Summary**

Microsoft Enterprise products are currently going through a revamp to align them with

.NET 3.5 and beyond. The new version of BizTalk Server, BizTalk Server 2009, will provide additional features to work in an SOA environment, which include the SQL and Oracle WCF

adapters shown earlier. It will provide support to use sa^Dppl>ejèjc as part of Visual Studio 2008 SP1 out of the box, which will enable easier consumption of data services without creating custom WCF behaviors. However, even the new version of BizTalk still has some way to go for queryable RESTful services, and there will be no support for data services. BizTalk

C H A P T E R 8 N U S I N G A D O . N E T D A T A S E R V I C E S W I T H B I Z T A L K

**283**

Server 2009 will be the last of its generation, paving the way for a new strategy in Microsoft code- named Olso. At the time of writing this new approach is under wraps in Microsoft. What is known is that this strategic approach will involve not only BizTalk, but also .NET 4.0, System Center, and the Visual Studio suite. The key component of this approach is the reintroduction of the Unified Modeling Language (UML). This will go some way toward bridging the gap between IT and business by providing business analysis with simple EDM- based modeling tools that can then be transformed into code. ADO.NET Data Services will play a key part of this approach because it will assist with how entities are surfaced from this modeling base and how they are activated from the cloud. To be able to query entities no matter where they are or what they are built upon is where Microsoft wants to be.

P A R T 4

The Future of ADO.NET

Data Services

**The ADO.NET Data Services journey has nearly come to an end. We have shown how this** **technology can be used to interface a wide ranging set of products that include Silverlight,** **AJAX, Popfly, and BizTalk.**

**So what is the future of ADO.NET Data Services? Its future lies within the slowly emerging** **technology called cloud computing. Cloud computing spans back through 20 years of desktop and server programming all the way to centralizing core processing. This shouldn’t be** **confused with mainframe programming, because it is much more than having a powerful** **server for each company. Cloud computing is more aligned with the concept of distributed** **computing, where hardware and software is distributed over multiple storage spaces and** **vast amounts of processing power, which has the flexibility to handle increasing load. This** **will appeal to corporate IT directors because it will lower their staff costs by effectively** **outsourcing some of their companies’ operational activities. The cloud computing dream** **will also enable smaller software companies to compete with larger firms by opening up** **the market. Microsoft has invested heavily in this approach by creating data centers in key** **locations, through which the company will supply both business process management** **software services and data as a service in the form of SQL Server Data Services.**

**Cloud computing also requires a new way of thinking about how users interact with their** **desktop. Rich Internet Applications (RIAs) such as Silverlight and AJAX solutions will provide the functionality of a desktop application but will run within the cloud. We will see** **ADO.NET Data Services and other WCF services providing a thin layer between the RIA and**

**the cloud. The ADO.NET Data Services framework will also be added to technologies that** **require a queryable RESTful layer. An example of this is the Windows Live Hotmail Photo** **API; in the coming months it is due to appear on top of SQL Server Data Services.**

**At the time of writing, the next version of ADO.NET Data Services is currently being planned.**

**It will provide alignment with the Entity Framework V2.0, WCF 4, and the .NET Framework.**

**It will also feature offline capabilities that will enable developers to access data services** **offline. All in all, Microsoft will carry on invested in ADO.NET Data Services because of its** **importance in the cloud computing strategy.**

C H A P T E R 9

Conclusion

**T**his final chapter ends the book with a summary of the areas that we have covered and where ADO.NET Data Services is heading. The ADO.NET Data Services framework is a key enabling technology that fits as part of Microsoft’s cloud computing strategy. It relates to a number of emerging technologies such as Microsoft’s cloud computing platform, SQL Server Data Services, Oslo, and the Entity Framework V2.0\. We then describe each of these new areas and how they relate to ADO.NET Data Services. Finally, we close out the book with the enhancements that are expected in the next version of ADO.NET Data Services, code- named Astoria vNext.

**Where Are We?**

ADO.NET Data Services is a new technology that is part of .NET Framework 3.5 Service Pack 1

and supports exposing data models as a set of queryable REST URI endpoints. ADO.NET Data Services exposes data that is represented by the Entity Data Model (EDM) via HTTP. This data can be interacted with through a thin layer of operations that map onto HTTP verbs (i.e., Create = POST, Read = GET, Update = PUT, Delete = DELETE). Following the core tenets of RESTful services, the entities exposed by the data service are addressable endpoints, which mean that it’s possible to navigate entities and their relationships using just a URL. ADO.NET

Data Services also provides a rich query framework that is used to control how data is retrieved through filtering, sorting, paging, and expanding entities. In addition, data has two serialization formats that allow it to be returned in either Atom or JSON formats. Rich client support is achieved with a Visual Studio plug- in or a command- line tool that is used to autogenerate a set of classes that represent the entities that have been exposed. The client assembly allows LINQ

queries against the entities, which are then transformed into a URL query. This provides a further layer of abstraction that enables developers to use familiar syntax. The HTTP layer allows ADO.NET data services to be platform independent.

The key features of ADO.NET Data Services that we have covered are the following: s 3URFACEADDRESSABLEENTITYSETSTHATCONSUMERSCANINTERACTWITHUSINGSTANDARD(440

verbs such as GET, PUT, POST, and DELETE

s 7ELLKNOWNFORMATSTOREPRESENTDATAUSING!TOMAND*3/.

s %XTENSIVESETOFQUERYSTRINGOPERATIONSTHATCANBEUSEDTOFILTERSORTPAGEAND

expand entities

s 1UERYINGSERVICESUSINGSTANDARD,).1SYNTAX

s 3URFACINGMULTIPLEDATASOURCESUSINGTHE%NTITY&RAMEWORK,).1TO31,ORCREATING

a custom CLR data source that supports EMqanu]^ha8P: and EQl`]pa]^ha8P: interfaces **287**

**288**

C H A P T E R 9 N C O N C L U S I O N

s 2ESTRICTINGENTITYACCESSTOREADWRITEUPDATEORNONE

s )MPLEMENTINGBUSINESSANDSECURITYLOGICUSINGQUERYANDUPDATE)NTERCEPTORS

s #REATINGSERVICEOPERATIONSFORMETHODSTHATDONTEXACTLYFITTHEEXPOSEDDATAMODEL

s "ATCHINGSUPPORTAVAILABLETOSENDMULTIPLE(440PAYLOADSTOTHESERVERINASINGLE

atomic operation

s /PTIMISTICCONCURRENCYCHECKINGTHATCANBESWITCHEDONTHEENTITYLEVEL

s #LIENTLIBRARYSUPPORTFOR.%4APPLICATIONSWHICHINCLUDE7INDOW&ORMSAPPLICA-tions, Windows Presentation Foundation (WPF) applications, and Web projects s !SYNCHRONOUSOPERATIONSSUPPORTEDINTHECLIENTLIBRARYTHATPROVIDESUPPORTFOR3IL-verlight applications

s !30.%4!*!8LIBRARYAVAILABLEFROM#ODE0LEXTHATISUSEDTOABSTRACTTHEDETAILSOFTHE

HTTP requests so that developers can work directly with the JavaScript objects s #ONSUMING!$/.%4$ATA3ERVICESINENTERPRISESERVERPRODUCTSSUCHAS"IZ4ALK

s #ONSUMING!$/.%4$ATA3ERVICESINMASHUPSUSING0OPFLY

**Cloud Computing**

If you have been living under a rock for the past year, you wouldn’t have heard about cloud computing. Cloud computing is a general term that describes anything that is based in the Internet. It is normally associated with developers who draw clouds in diagrams indicating where services or how systems communicate with each other. Cloud computing also incorporates such well- known trends as Web 2.0 and Software as a Service (SaaS), and more recently Data as a Service (DaaS). Its aim is to change the way we compute, moving from traditional desktop and on- premises servers to services and resources that are hosted in the cloud.

ADO.NET Data Services often seems to be mentioned in the same breath as cloud computing, which is the reason for covering this topic. However, before we dive into how ADO.NET

Data Services fits into this arena, we’ll first try to explain the benefits and drawbacks of cloud computing along with describing the service offerings from the key players.

**Benefits of Cloud Computing**

There are clearly benefits in building applications using cloud computing, some of which are listed here:

s **Zero up- front investment**: Delivering a large- scale system costs a fortune in both time and money. Often IT departments are split into hardware/network and software services. The hardware team provisions servers and so forth under the requirements of the software team. Often the hardware team has a different budget that requires approval.

Although hardware and software management are two separate disciplines, sometimes what happens is developers are given the task to estimate CPU cycles, disk space, and so forth, which ends up in underutilized servers.

C H A P T E R 9 N C O N C L U S I O N

**289**

s **Usage-based costing**: You pay for what you use, no more, no less, because you never actually own the server. This is similar to car leasing, where in the long run you get a new car every three years and maintenance is never a worry.

s **Potential for shrinking the processing time**: If processes are split over multiple machines, parallel processing is performed, which decreases processing time.

s **More office space**: Walk into most offices, and guaranteed you will find a medium- sized room dedicated to servers.

s **Efficient resource utilization**: The resource utilization is handed by a centralized cloud administrator who is in charge of deciding exactly the right amount of resources for a system. This takes the task away from local administrators, who have to regularly monitor these servers.

s **Just-in-time infrastructure**: If your system is a success and needs to scale to meet demand, this can cause further time delays or a slow- performing service. Cloud computing solves this because you can add more resources at any time.

s **Lower environmental impact**: If servers are centralized, potentially an environment initiative is more likely to succeed. As an example, if servers are placed in sunny or windy parts of the world, then why not use these resources to power those servers?

s **Lower costs**: Unfortunately, this is one point that administrators will not like. If you have people administrating your e-mail server and network along with support staff doing other cloud- based tasks, this workforce can be reduced. This saves costs, though it also reduces jobs.

**Drawbacks of Cloud Computing**

There are some obvious drawbacks to cloud computing, which can be summarized into four key areas: security, reliability, speed, and contractual obligations. These challenges must be overcome by a chief technology officer before entering cloud computing. So when should you use cloud computing and when not?

When to use cloud computing:

s 9OUHAVESHORTTERMREQUIREMENTSSUCHASEXTRASTORAGESPACEORINFRASTRUCTURETHATIS

needed for a business idea that can’t wait for hardware procurement.

s 9OUWANTTOUSESIMPLEAPPLICATIONSTHATDONOTREQUIREEXTENSIVEMONITORINGBYSUP-port personal.

When not to use cloud computing:

s 9OURSYSTEMINVOLVESSTORAGEORPROCESSINGOFPERSONALSENSITIVEDATATHATHASASSOCI-ated consumer protection laws.

s 9OUUSEAPPLICATIONSTHATREQUIREREGULARMONITORINGBYSUPPORTSTAFF

**290**

C H A P T E R 9 N C O N C L U S I O N

In the following sections, we explore the questions that need to be asked for the four key areas.

Security

The security concerns of cloud computing are high on the agenda for most corporations. They want to make sure that their data is secure and won’t be used against them in the future. In regards to security, some of these high- level questions need to be answered: s 7HEREISTHEDATAPHYSICALLYSTORED

s (OWSECUREISTHEFACILITY

s $OESTHEFACILITYMEETTHE0#)$ATA3ECURITY3TANDARDACCOUNT protection standards)?

Reliability and Speed

The reliability of the cloud service and speed of access is important to many businesses. If data isn’t physically located in data centers nearby, the law of physics come into play, because data has farther to travel (over various network links), which takes more time.

s (OWRELIABLEISTHESERVICE

s (OWREGULARLYISTHEDATABACKEDUP

s $OTHEDATACENTERSHAVEHIGHSPEEDLINKS

s )STHEREMORETHANONEHIGHSPEED link available in case one fails?

Contractual Obligations

The most important part of cloud computing that all large corporations need to look at is the contractual obligations of the vendor. This will involve a team of lawyers to hash out exactly what will be in the contract between you and the vendor. Top- level items that should be covered are the following:

s 7HAT3ERVICE,EVEL!GREEMENT3,! is needed for uptime? (Typically you want “four nine” uptime, that is, 99.9999% of the time.)

s 7HATHAPPENSIFTHECONTRACTISTERMINATED7ILL)LOSEMYDATA

s 7HATHAPPENSIF)DONTPAYABILL7ILLTHESERVICEBESWITCHEDOFF

s (OWLONGISTHEMINIMUMAGREEMENTINPLACEFOR

s 7HATLEVELOFINSURANCELIABILITY cover does the vendor have?

**Main Players**

Over the last two or three years a lot of R&D money has been invested by some of the largest IT

companies. The following section gives an objective view of the activities in cloud computing by companies listed in Table 9-1.

C H A P T E R 9 N C O N C L U S I O N

**291**

**Table 9-1.** *Ranked Cloud Computing Companies*

**Company**

**Service Offerings**

)"-

"LUE#LOUD, which is based upon the Hadoop Open Source project.

Google

Google AppsACLOUDCOMPUTINGOFFERINGINCONJUNCTIONWITH)"-

Yahoo

Cloud computing research. Yahoo is a major sponsor of the Hadoop open source project.

Amazon

Simple Storage System (S3),%LASTIC#OMPUTE#LOUD%# 3IMPLE$"

Simple Queue Service (SQS), Amazon Web Services.

Salesforce.com

Force.com

Microsoft

Windows Azure, SQL Server Data Services (SSDS), Hosted Exchange, LiveMesh, FeedSync, CRM, and SharePoint.

IBM

)"-ISTOLAUNCH"LUE#LOUD to the corporate sector in 2008\. The proposed offering will allow corporation data centers to operate like the Internet by enabling access across a distributed, GLOBALLYACCESSIBLEFABRICOFRESOURCES)"-SAIMISTOBREAKINTOTHE7EBMARKETBYHELP-ing clients take advantage of cloud computing architecture that integrates with their existing

)4INFRASTRUCTUREVIA3/!BASEDWEBSERVICES%SSENTIALLYTHISREPRESENTS)"-S%NTERPRISE

initiative, which aims to replicate Web 2.0 in the enterprise. This computing power will be based upon open standards, namely the Hadoop Open Source project—an implementation of the Google File System.

Google

Google is currently one of Microsoft biggest rivals. Their rise in the last 8 years has been momen-tous due to the massive amount of advertising revenue from their popular search engine. Trust us when we say there is no love lost between Microsoft and Google. Google has stated that it wants to eventually overtake Microsoft’s grip on the desktop market and has started to work toward this aim by targeting Microsoft Office, which accounts for 50 percent of all of Microsoft’s revenue.

Google has done this by providing a number of “cloud- based” services that were introduced in 2005 with Gmail, a free service that is similar to Windows Live Hotmail. The difference is that Gmail is based upon a flexible storage system that allocates any available space to users, giving users an average three times as much space as Microsoft’s Hotmail system. This caused Micro-SOFTTOINCREASEUSERSALLOCATIONTO'"'MAILISALSODIFFERENTFROM(OTMAILINTHATTHE'OOGLE

search engine will provide ads based upon the content of the e-mail that users are reading. This provides a source of revenue for a free e-mail service. Gmail is now branded within a suite of tools called Google Apps. Google Apps is an online set of office tools that includes word processing, spreadsheets, and presentation software.

This suite of tools are similar to an early version of MS Office; if you just want to create a simple document or a spreadsheet, why do you need all the extra features that MS Office provides? Additionally, Google Docs allows the sharing of files between users to promote collaboration. Thus, if a file is being edited within Google Docs, there is no need to attach it to an e-mail. The business model is to provide Google Docs as a free service that allows files up to a certain size to be uploaded and shared. These online services are aimed at the consumer and have barely tapped the lucrative commercial market. Part of the issue is that Google’s offerings

**292**

C H A P T E R 9 N C O N C L U S I O N

are simply not yet trusted by large corporations because most of Google’s products have a “beta”

tag associated with them. The reason is not due to the offering itself, but that Google hasn’t yet built a track record, which Microsoft has. In the case of Google’s e-mail offering, corporations need to make sure that it’s secure from hackers and spies.

Even Google concedes that its services don’t have the bells and whistles that Microsoft products currently have, such as centralized e-mail backups that help them comply with regulatory rules. If an IT director goes with Google because of the cost difference compared to Microsoft, the director could be putting his neck on the line; most executives won’t do this, which is the reason why Microsoft has a large foothold in its operating systems and the MS

Office suite.

&INALLY'OOGLEHASALSOFORMEDAPARTNERSHIPWITH)"-ONITSCLOUDCOMPUTINGSTRATEGY

WHICHWASMENTIONEDPREVIOUSLY4HISJOINT)"-'OOGLECLOUDWILLRUNON,INUX)"-WILL

supply the hardware and Google the software.

Yahoo

Yahoo, which has been in takeover negotiations with Microsoft recently, is looking to unleash a cloud computing strategy by providing research money for the fourth largest supercomputer in the world, based in Pune, India. Yahoo hopes that the result of this research will provide a cloud computing technology that will rival Amazon’s S3 and Microsoft’s SSDS. Similar to

'OOGLEAND)"-SPROJECTSTHISWILLALSOBEBASEDUPONTHE(ADOOPOPENSOURCEPROJECT4HE

guiding principles are to provide a service that is reliable, robust, simple to use, and highly scalable; provide multiple rich access format; include rapid provisioning for new storage; and is operationally cheap. The four known products based on this approach are Yahoo oneConnect, Clippl, Live, and NewsGlobe. These products are consumer based, which allows easier sharing of videos and blogs along with mashup capabilities using Yahoo news and maps.

Amazon

When AmazonWASESTABLISHEDBY*EFF"EZOSIN3EATTLEITWASONEOFTHEFIRSTMAJORCOMPANIES

to sell goods over the Internet. The original idea was to be an online book store through which users could search for and buy the latest titles. This was coupled with an extensive supply chain and distribution model. Amazon was one of the few successful Internet companies to ride out THEBURSTOFTHEDOTCOMBUBBLE"UILDINGONITSSUCCESSFULONLINEBOOKSTORE!MAZONSTARTED

to branch out into other retail areas such as supplying CDs, DVDs, software, and electronic items.

Due to the increase in its product line, the Amazon web site now attracts 615 million visitors according to a Compete survey, twice that of Wal- Mart. In fact, books are sold more than any other product on the Internet. Amazon delivers 40% of its sales through affiliates who list ANDSELLPRODUCTSONTHE!MAZONWEBSITE!MAZONREQUIRED""SERVICESTOACCOMMODATEITS

affiliates, now numbering in the thousands. This resulted in the launch of the Amazon Web Services project in 2002\. What started as a project to assist Amazon buyers and sellers has now turned into a full- scale cloud computing platform. Amazon has four key products that it provides under the Amazon Web Services banner: the Simple Storage Service, Elastic Compute Cloud, 3IMPLE$"AND3IMPLE1UEUE3ERVICE3ISANONLINESTORAGESYSTEMTHATALLOWSANUNLIMITED

NUMBEROFDATAOBJECTSUPTO'"INSIZETOBESTOREDINITANDTHENDISTRIBUTEDVIA(440OR

"IT4ORRENT

C H A P T E R 9 N C O N C L U S I O N

**293**

There is a service charge for data stored and transferred. EC2 is a virtual site farm that allows users to run diverse applications from simulations to web hosting (even Microsoft- hosted prodUCTS 3IMPLE$"ALLOWSUSERSOFTHE3AND%#SYSTEMSTOUTILIZEAHIGHPERFORMANCEDATABASE

SYSTEM3IMPLE$" has no schema and stores data heterogeneously across disks. A simple API for STORAGEANDRETRIEVALISPROVIDEDTODEVELOPERS3IMPLE$"SHOULDNTBECONFUSEDWITHATRADI-tional relational database model. SQS is a hosted queue that provides a location to store messages while they travel between two endpoints. SQS acts in a way similar to MSMQ and MQSeries.

**ELASTIC COMPUTE CLOUD (EC2)**

Amazon claims that up to 300,000 developers are working with EC2\. The Elastic Compute Cloud is a collection of Amazon Virtual Machine Images (AWI) stored over thousands of servers. The best thing about the Amazon Virtual Machine is that it can be used with a wide range of operating systems including Linux and Windows. This means that databases such as SQL Server, Oracle, and MySql can be run in the cloud. We would relate the EC2 to EMC’s VMWare Server virtualization where resources can be divided up into separate machine images.

Amazon has been in the cloud computing space a lot longer than Google and Microsoft and has created a solid set of infrastructure services. Unfortunately, many people still regard the company as a fancy bookshop, and time will tell as to whether Amazon will be able to compete with recognized software companies such as Microsoft and Google.

Salesforce.com

Salesforce.com was established in 1999 in San Francisco by former Oracle executive Marc

"ENIOFF)THASBEENONEOFTHEMOSTSUCCESSFULPROVIDERSOF3AA3VIAITS#USTOMER2ELATIONSHIP

Management (CRM) software. The reason for the success stems from its current platform, Force.

com, which allows developers to create add- on applications. This is similar to the Microsoft model: provide the nuts and bolts, and developers do the rest. This has created a huge following, with even some of the largest corporations opting to use Salesforce.com’s online services. What started as a CRM- based company has now developed into Salesforce.com supplying services for applications such as human resource management, resource planning, and supply chain management. All these run under the Force.com platform, which is the cloud infrastructure used to run Salesforce.com’s SaaS applications. Force.com is the latest generation of the SalesForce.

com platform, and it appeals to a wider audience than just salespeople. The company uses this platform to enable developers to create new visual interfaces, workflow services, integration WITH,/"SYSTEMSANDDATABASESERVICESFROM3/!BASEDCOMPONENTS&ORCECOMISDEFINITELY

the front runner in the cloud computing arena; whether the Oslo strategy (see the “Oslo” section later in this chapter) will create a platform similar to Force.com remains to be seen.

**294**

C H A P T E R 9 N C O N C L U S I O N

Microsoft

As an analogy of Microsoft’s path to the cloud over the last 30 years, take the hit song “Vida La Vida,” which translated means “Live the Life,” off the latest Coldplay album. It’s a song about a king who has everything, and the crowds would always cheer every time they saw him.

Unfortunately, power went to the king’s head, and soon he became a dictator; now the people all talk about a revolt and revolution.

-ANYKNOWTHE-ICROSOFTSTORYWITHAYOUNG"ILL'ATESSELLING-3$/3TO)"-INTHE

early 1980s. That one sale helped Microsoft in the development of one the most popular desktop platforms ever: Microsoft Windows. The rise of Microsoft in the 1980s and 1990s SEEMEDTOBEUNSTOPPABLE-ANYSAYTHATPOWERWENTTO"ILLSHEADWHENTHEFOUNDERDIS-counted the Internet as a passing fad and was quoted in 1993 as saying “The Internet? We are not interested in it.” Oh how times have changed. Competitors such as Google, Apple, and Salesforce.com are aspiring to take Microsoft’s throne, and now even Microsoft’s most prized asset, MS Office, seems to be threatened. Microsoft’s approach of providing software for a license fee is dying, and its business model must change to meet the new Web 2.0

generation.

The wakeup call arrived when Microsoft missed securing some serious revenue (around two billion dollars) by not providing an online CRM tool before Salesforce.com. Around this time was when Microsoft started to fundamentally change its business model from charging a license fee for individual SKUs to hosting software for a fee. To accommodate this new direction, Microsoft has invested millions of dollars in providing high- class data centers to support its cloud computing offerings.

The first of Microsoft’s software to be cloud- aware was its MSN Messaging and free Hotmail services, which are now under the name Windows Live Hotmail. Next came the Enterprise Server products such as Microsoft Exchange, SharePoint, and more recently CRM 4.0.

4HENEXTWAVEWILLBE31,3ERVERUNDERTHENAME31,3ERVER$ATA3ERVICES "IZ4ALK3ERVER

(under the code name Oslo, which also includes the next version of Visual Studio, System Center, and .NET Framework 4.0), and finally even its precious operating system (Cloud OS)!

3TEVE"ALLMERTHENEW#%/AT-ICROSOFTEXPLAINSTHATPROVIDINGTHESETYPESOFSERVICESGIVES

Microsoft further sales channels by providing value-added services such as support and “up time” guarantee bonuses. The timeline for Microsoft’s migration to the cloud is illustrated in Figure 9-1.

C H A P T E R 9 N C O N C L U S I O N

**295**

2010

s7INDOWS!ZURE

s/SLO

s7&7#&h$UBLINv

2008/09

s31,3ERVER$ATA3ERVICES

s%XCHANGE/NLINE

s3HARE0OINT/NLINE

s,IVE0HOTOS

2007

s(OSTED#2-

s,IVE-EETING

s/FFICE#OMMUNICATIONS/NLINE

s(OSTED%XCHANGE(OSTED3ERVICES

s7INDOWS,IVE3PACES

2006

s,IVE-ESH

s7INDOWS/NE#ARE

!NTIVIRUS

2005

s7INDOWS,IVE-ESSENGER

1999

s-3.-ESSENGER

**Figure 9-1.** *Microsoft Cloud Computing timeline* **Where Does ADO.NET Data Services Fit In?**

Now that you have read about the benefits and drawbacks of cloud computing and who the main players are, you are probably wondering where ADO.NET Data Services fits in. Presently, the answer is yes it fits into the cloud, because you can expose data sources and use a RESTful HTTP

interface to access them. This can be considered in the cloud, can’t it? Well, this all depends on your point of view. Presently, it is not possible to host a data service on anything other than the Windows Server that runs it, which is deemed “on- premises.” This means that you can’t just upload it to one of the cloud computing vendors described. The more likely position for ADO.

NET Data Services in the cloud is as an enabling technology over the AtomPub protocol that will provide a standard way of querying resources over HTTP.

This has already started to happen with the announcement in February 2008 that the Windows Live Hotmail Photo API will provide AtomPub support, which will allow ADO.NET

Data Services framework–style access to the service. SSDS will also provide similar support for AtomPub and eventually ADO.NET Data Services. These services can be split into three categories: consumer, infrastructure, and on- premises. The consumer and infrastructure services are hosted in the cloud by Microsoft or a cloud computing vendor, whereas the on- premises services that are currently supported by the ADO.NET Data Services framework are hosted by the client company. The ADO.NET Data Services framework provides a unified model to access these different types of services over the AtomPub protocol as shown in Figure 9-2.

**296**

C H A P T E R 9 N C O N C L U S I O N

Unified Development Story

.Net and

ASP.NET

Third-Party

Visual Studio

AJAX Library

Silverlight

Integration

Components

Atom Pub

ADO.NET Data Services Framework

Consumer

Infrastructure

On-Premises

Services

Services

Services

Windows Live

Application-Based

Spaces

Storage

Data Services

Framework over

...

SQL Server Data

SQL, etc.

Services

Microsoft Synchronization Framework

**Figure 9-2.** *ADO.NET Data Service framework: consumer, infrastructure, and on- premises* Having data islands for each of these types of services could cause another issue because suddenly you lose your single view of the data. This is solved by the Microsoft Synchronization Framework (MSF), a general- purpose synchronization framework that allows you to synchronize between different data storage systems whether they exist on- premises or up in the cloud. This is achieved by setting up one or more endpoints that form a sync topology that determines how the data is synchronized into a single storage point, which is usually in SSDS.

Also, MSF uses a provider pattern, which means that it can be used to synchronize multiple DATASTORESSUCHAS!CCESSDATABASESSPREADSHEETSV#ARDS8-,DOCUMENTSANDSOON4HIS

“could” give you a single view of your entire data collection. MSF also has features that allow you to set up automated synchronization tasks based upon changes in the data sources . . .

very neat.

**One for the Road**

Interested in what a likely cloud operating system could look like? A decent product available on the market, eDesk Online, is one of first examples of such a system. It allows document management, word processing, spreadsheet, CRM, and e-mail access in a web- based desktop- type environment. eDesk Online seems to be clearly ahead of the pack at the time of writing. To view demos of eDesk, navigate to dppl6++sss*aàogkjheja*_ki and click the link See the demo of eDesk Online; an interactive browser will appear as shown in Figure 9-3\. The company promises in the future the same look and feel over multiple devices such as mobile phones, TVs, and so forth.

![Image 78](index-300_1.jpg)

C H A P T E R 9 N C O N C L U S I O N

**297**

**Figure 9-3.** *eDesk web operating system*

**SQL Server Data Services**

SQL Server Data Services is Microsoft’s hosted cloud solution for databases and shares very similar concepts to Amazon’s S3 database. The underlying architecture consists of three layers. The first layer is the Global Data Services layer, which is used for existing services such as Windows Live Hotmail. The second layer is a set of Microsoft SQL Server instances that operate in a grid computing formulation in global data centers. The top layer is the interface to these SQL services, and it provides the core SSDS functionality that is visible to developers.

Developers can access their data using either a REST or SOAP interface.

SSDS shares the basic concept of a database as you can store data, but it isn’t a traditional 2ELATIONAL$ATABASE-ANAGEMENT3YSTEM2$"-3). There aren’t any features such as tables, keys, views, or stored procedures. There isn’t a database schema, and even standard SQL isn’t supported. This is similar to other major cloud database services, where a simple, discreet subset OFSTANDARD2$"-3FUNCTIONALITYISPROVIDED4HEKEYREASONFORTHISISITSNECESSARYTODEPRECATE

THESEFEATURESTOACHIEVESCALABILITYANDPERFORMANCEHAVING2$"-3FEATURESCAUSESRESOURCE

bottlenecks that could affect other users. Therefore, the aim of SSDS is to provide a lightweight database model that can be used to store collections of different data in nonrelational containers.

The core objectives of SSDS are as follows:

s **Location independent**: Data can be provided at any place at any time (works well when using the MSF).

s **Agility**: The solution provides a simple, flexible data model that supports REST and SOAP protocols.

s **Scalability**: Storage can scale without limits; businesses pay only for what they use.

**298**

C H A P T E R 9 N C O N C L U S I O N

s **Business SLA**: SSDA aims to be highly available, reliable, and secure. Most importantly, downtime is underwritten by Microsoft.

The basic concept of SSDS can be represented by the acronym ACE, which stands for Authority, Container, and Entity (ACE). Figure 9-4 illustrates this concept.

s Akin to a Database

Authority

s Unit of Geolocation

s Maps a DNS to a

Microsoft data center

Contains

s Akin to a Table

s Unit of Geolocation

Container

s Maps a DNS to a

Microsoft data center

Contains

s Akin to a Row in a Database Table

s Property Bag of Name/Value Pairs

Entity

s All entities contain distinguished

system properties (ID, Kind, Version)

and one-to-many flexible properties

that are dynamic

**Figure 9-4.** *Basic SSDS components*

At the top of the tree is the Authority, which relates to a database. When an Authority is provisioned, it is assigned a DNS name that maps to a specific geographic location. The Authority is used as the billing unit for any data that is employed. An Authority can hold zero or more Containers. A Container is similar to a table with the difference that it doesn’t require a schema to describe it. This allows you to store a set of heterogeneous entities in a single Container. Containers contain entities that are property bag name/value pairs. There are two categories of entities that are supported: distinguished system properties and flexible properties.

Distinguished properties are common to all entities and include an E@, Gej`, and Ranoekj.

The E@ is the unique identifier for the entity. The Gejìs used to categorize similar entities together (e.g., ?epu or ?qopkian); due to having no schema, the same Gej` doesn’t guarantee the same structure. The Ranoekj is the current version of the entity and gets updated on every operation against it.

C H A P T E R 9 N C O N C L U S I O N

**299**

The second category of property is flexible properties, which the developer can use to specify the columns and format of how data is stored by the application. Flexible properties can be made up of opnejc, à_ei]h, ^kkha]j, `]papeia, and ^ej]nu data types. The flexible properties by default are indexed automatically up to the first 256 bytes.

To access the SSDS, a scope needs to be created that points to the service’s DNS. When accessing Containers and entities, the REST interface experience is similar to that of ADO.NET

Data Services: you can access a Container in a way similar to how you would access an entity set.

The difference is SSDS doesn’t contain the extensive query support of ADO.NET Data Services.

The long list of Microsoft’s target customers for SSDS will include small and medium- sized businesses looking to offload costs, developers looking to avoid infrastructure investments for data- intensive apps like mashups, and enterprises that might want easy archival and collaborative access to data sets.

ADO.NET Data Services will provide a standard RESTful query interface to the data stored in SSDS. However, it is currently not aligned with SSDS today (see the “Astoria vNext” section later in this chapter).

**Oslo**

Oslo is the code name for a project to update Microsoft technologies to service oriented ARCHITECTURE3/! ANDWILLAFFECTMULTIPLEPRODUCTSANDFRAMEWORKSINCLUDING"IZ4ALK.%4

Framework 4.0, Visual Studio 10, and Microsoft System Center. The core foundation of this alignment is to provide a standard modeling platform that can be reused across a wide range of domains and which enables developers to write applications at a more abstract level. The goal is to reduce the gap between the model and the actual software that is eventually deployed by the developer. Microsoft wants to achieve this by providing a set of tools that will make developers program on the model itself, which effectively will keep it in sync with the original business model and in turn the documentation of the system. It will enable companies to easily create SaaS for their customers. The features of Oslo as outlined in the original unveiling are as follows:

s **Server**"IZ4ALK3ERVER will provide the core foundation for distributed applications.

s **Services**"IZ4ALK3ERVICES6ERSION will provide a set of services that will allow developers to cross organizational boundaries using centralized security delegation and identity services.

s **Framework**: .NET Framework 4.0 will be enhanced to include model- driven development for Windows Communication Foundation and Windows Workflow Foundation.

s **Tools**: Visual Studio 10 will contain a set of new tools that help with the end-to- end application life cycle. This is achieved by investing heavily in UML development tools.

Presently, UML tools are used by developers as an afterthought for documentation purposes, for example, generation of a class diagram. The idea is for developers to use UML diagrams while developing.

s **Repository**: There will be investments in server products that will allow a core metadata repository for SOA services. This database technology will provide a centralized storage of composite application components and workflows along with web service contracts. It will also store configuration and discovery models that are required by system management tools. (We predict that this will probably be stored in the SSDS.)

**300**

C H A P T E R 9 N C O N C L U S I O N

This is Microsoft’s approach to delivering SaaS for the next 10 years, so it shouldn’t be under-estimated. The aim of this approach is for companies to plug into Microsoft core cloud- based services and eventually even host them fully using Microsoft data centers. Most companies cannot afford the infrastructure investments that are required for SOA services, so if Microsoft can supply inexpensive cloud services, it could claim the market. Microsoft also recognizes that most companies will not just jump into the cloud without a reason, but making the development expe-RIENCEANDSOFTWAREDELIVERYCOMPELLINGISLIKELYTOCHANGEPERCEPTION)FYOULOOKAT6ISUAL"ASICS

adoption in the early ’90s, you will understand this reasoning.

At the time of writing, we don’t know exactly how ADO.NET Data Services will fit into this picture. However, we predict that ADO.NET Data Services will probably appear in the repository project as another service that can be used as part of the model. Microsoft also may bake the ADO.NET Data Services framework into its new WCF 4.0 approach, which will extend its current .NET 3.5 out-of-the- box REST support. WCF 4.0 will ship with a REST Starter Kit that provides the following Visual Studio project and item templates for common RESTful scenarios: REST Singleton Service, REST Collection Service, Atom Feed Service, Atom Publishing Protocol 3ERVICEAND(4400LAIN8-,3ERVICE

**Entity Framework V2.0**

Entity Framework V1.0 is an extensive object relational mapping (ORM) for developers. Unfortunately, it currently has a number of shortfalls, which some people **really** don’t like: s )NORDINATEFOCUSONTHEDATAASPECTSOFENTITIESLEADSTODEGRADEDENTITYARCHITECTURES

s %XCESSCODEISNEEDEDTODEALWITHTHELACKOFLAZYLOADING

s 4HESHAREDCANONICALMODELCONTRADICTSSOFTWAREBESTPRACTICES

s ,ACKOFhPERSISTENCEIGNORANCEvCAUSESBUSINESSLOGICTOBEHARDERTOREADWRITEAND

modify, causing development and maintenance costs.

s %XCESSIVEMERGECONFLICTSOCCURWITHSOURCECONTROLINTEAMENVIRONMENTS

The Entity Framework team created the framework using a traditional Microsoft design process, which prevented them from getting early feedback in the design process. The Entity Framework, although very usable, still has some way to go for a lot of mainstream developers.

The Entity Framework team has recognized this and is now following the transparent design approach that was used as part of the ADO.NET Data Services project.

Following are some of the new features that will be in Entity Framework 2.0: s 'ENERATINGTHEDATABASESCHEMAFROMTHE%NTITY&RAMEWORKMODELINSTEADOFTHE

other way around

s 5SINGSTRUCTURALANNOTATIONOFENTITYSCHEMASINSTEADOF8-,ATTRIBUTES

s !DDRESSINGPERSISTENCEIGNORANCEBYSUPPORTING0LAIN/LD#,24YPES0/#/ CLASSES

and allowing bare .NET types to be used in the Entity Framework so that Entity Framework–specific attributes do not need to be added

s 3UPPORTFORIMPLICITLAZYLOADINGOFENTITIES

s 4RANSPARENTCACHINGSUPPORT

s 3UPPORTOFCOMPUTEDPROPERTIESON%NTITY$ATA-ODELS

C H A P T E R 9 N C O N C L U S I O N

**301**

What does the Entity Framework V2.0 mean for ADO.NET Data Services? Well, presently ADO.NET Data Services is not coupled to the Entity Framework; it only provides first- class support for the Entity Framework. Due to this integration, if we were using the Entity Framework to surface a data source, we wouldn’t need to add anything extra onto the model because it just transparently provides support for querying and updating our data source. If the Entity Framework model were to change dramatically with no backward support, the ADO.NET Data Services team would have to align it to the new version.

**Astoria vNext**

The Astoria (ADO.NET Data Services) team is currently working on the next version of the framework, code- named Astoria vNext. Members of the initial ADO.NET Data Services project team took the approach of sharing their experiences with the public through a transparent design process. This helped the team to deliver a framework that customers really wanted. In the next version, the same approach will be taken, and the team will post day-to- day design challenges on its blog site (dppl6++^hkco*iòj*_ki+]opkne]pa]i%. The team will also answer questions on bugs, queries, and so on, on its Microsoft forum page (dppl6++bknqio*ie_nkokbp*

_ki+IO@J+OdksBknqi*]olt;BknqiE@9-0/,). Also, to help illustrate some of these challenges, Channel 9, which you’ll find on the blog site, will be used to post some short videos from the team.

The current version of the framework was created during the same time as Microsoft proposed a number of large initiatives such as SSDS, Entity Framework, and so forth. The goal of the next release is to align these technologies and to add functionality that wasn’t included in the first release.

In particular, the following major points will be addressed in the next release of ADO.NET

Data Services:

s %NRICHEDDATASOURCEPLUGININTERFACESTOSUPPORTHIGHSCALABILITYSUCHAS-ICROSOFT

hosted services and the needs of such infrastructures via dynamic metafeeds s %NRICHEDCLIENTPROGRAMMINGSUPPORTANDDEEPERINTEGRATIONWITHCURRENTANDFUTURE

app framework investments across Microsoft

s #ONTINUEDDRIVETOWARDSUPPORTFORSTANDARDSSUCHAS!TOM0UB

s #REATIONOFAFRIENDLYFEEDSFEATURETOENABLERICHMASHUPSCENARIOS

s /FFLINE!$/.%4DATASERVICES

s !LIGNMENTWITH31,3ERVER$ATA3ERVICES

s !LIGNMENTWITH%NTITY&RAMEWORK6

s 0LAIN/LD8-,3UPPORT

s !30.%4@]p]Oanre_a@]p]Okqn_a server control

The rest of this section expands upon some of the preceding points.

**Enriched Data Source Plug- in to Support High Scale Needs** This is still early in the design process and will be used to address high- scalability requirements to help serve thousands of clients. The current concerns are that when too many .NET

**302**

C H A P T E R 9 N C O N C L U S I O N

types are used to represent the model, a hit occurs on how the service represents these types.

To address this concern, the new design will attempt to reduce the number of .NET types loaded by dynamically determining the metadata when the service is called.

**Friendly Feeds**

When a data source is surfaced to a data service, it can then be exposed to multiple clients using one of the two supported serialization formats, Atom and JSON. The choice of this format would DEPENDONTHETYPEOFCLIENTTHATITISINTENDEDFOR&OREXAMPLEIFTHECLIENTISAN!*!8APPLICA-tion, you would opt for the JSON format; for other types of clients, you would use the Atom format because this is what is hard- coded into the client library. The rules of both these formats are fixed so that the client assembly knows exactly how to serialize the data into the appropriate entity types. The team received feedback on whether it would add the ability to control how this format is output from the service, which could be when the data needs to be ordered differently or if another type of client needs to access the data in a different format. This situation could occur in cases when the data is used in a mapping mashup. In such a mashup, you might want to combine geoencoded external data with a Virtual Earth display. In the current version of the Virtual Earth V5.0 API, there is now support to load a GeoRSS microformat feed that automatically displays RSS data in Virtual Earth. This cuts down on development time because all you need to do is to point Virtual Earth at the GeoRSS feed URL, and the API will take care of displaying the push- pin points in the map. Presently, if you wanted to create this mashup, you would need to read the Atom feed first and then add each of the push- pin points to the Virtual Earth map, which involves unnecessary code.

**WHAT IS A GEORSS FEED?**

GeoRSS, or Geographically Encoded Objects for RSS, is an initiative to help RSS readers digest geographi-cally tagged feeds. It supports basic geometries in the format such as point, line, box, and polygon. The main usage of the format has been in mashups, where this data is used to display a number of points or polygons in a mapping interface such as Google Maps and Virtual Earth. For a neat example of what you can use this format for, see the Joey tracking application at dppl6++^hkc*q^hel*_ki+]n_derao+

ejpacn]pejc)q^hel)clo)pn]_gejc)sepd)pqbpo)qjeranoepu)^qo)pn]_gejc)]llhe_]peon.

The team has recognized this need and is thinking of adding a feature that will allow developers to control ADO.NET Data Services serialization formats. The name of this enhancement is dubbed by the team as “friendly feeds.” Obviously, this will break existing client code, so the team is working on adding protocol version numbers to the feeds that are produced by these customizations. The friendly feeds feature is intended to be used in Atom feed customizations and will not apply to any other nonfeed formats such as JSON; that is, its intention is not to enable building other serializations.

C H A P T E R 9 N C O N C L U S I O N

**303**

**Offline ADO.NET Data Services**

If you want to interact with a data service, you need to be online to connect to it and query against it; once you go offline you can’t access the service. If you were developing a Silverlight application that accessed a service and you wanted to work on it on a plane while traveling to Australia, you would copy the database locally and resurface a copy of the data service. Once you landed, you would then need to point the Silverlight application to the real database. If you updated any important data in your local copy, you would need to write a script to extract this to the data service’s live database. This is one of the situations that the offline ADO.NET

Data Services feature aims to address.

This feature will be implemented by combining MSF to create offline- capable applications that have a local replica of the data. Once a network connection becomes available, the synchronization process using the MSF takes place. The user experience for this feature will be transparent:

**1.** In Visual Studio, the user will select to take data service offline.

**2.** The ADO.NET Data Services framework copies the metadata from the service and creates a SQL schema for it in a local SQL Server Compact 3.5 database.

**3.** An MSF replication profile is also created.

**4.** When the user chooses to make the data service online, a synchronization process is performed in the background between it and the hosted data service.

**Alignment with SQL Server Data Services**

There currently isn’t any support in SQL Server Data Services for ADO.NET Data Services, even though REST can be used to access data in the cloud. The primary reason for this mismatch is that the teams initially had different objectives: one to provide on- premises cloud services, and the other to provide hosted infrastructure services. Ideally the same framework should be used in both situations. This alignment was originally thought to be straightforward, as it should just be the case of mapping the query language differences. However, there are a number of deep- rooted challenges in the fundamental way these two technologies work: s !$/.%4DATASERVICESWORKONASINGLECONSISTENCYDOMAINTHATMAPSTOASINGLEDATA source. This domain is similar to a Container in SSDS. However, in SSDS Containers can span multiple consistency domains, and queries can be made that span more than one.

The alignment would need ADO.NET Data Services to be able to support more than one domain.

s %NTITIESIN33$3DONOTREQUIREASCHEMABUTINDATASERVICESTHEYREQUIRETYPESTHAT

map to the EDM schema.

s -ULTITENANCY is a fundamental concept in SSDS, but not in ADO.NET Data Services.

This could have security implications for data services.

**304**

C H A P T E R 9 N C O N C L U S I O N

**WHAT IS MULTI-TENANCY?**

In multi- tenancy software architecture, an instance of a particular piece of software is used to serve multiple clients (the tenants). This is achieved by virtually partitioning the data and the service to each tenant.

This ensures that there is further protection against unwanted visitors.

Many argue that the alignment is not necessary because they want SSDS to remain lightweight and flexible, and they feel that if they need to conform to the Entity Data Model, these aspects of SSDS will be killed. However, the SSDS team aims to please both parties by supplying support for both the Entity Framework EDM model and the flexible model of SSDS. This will be achieved by giving a choice as to whether the Containers are schema based or flex entities.

Time will tell how these technologies will be aligned.

**ASP.NET DataServiceDataSource Server Control**

In demonstrations, the ADO.NET Data Services team used an ASP.NET data server control to bind ASP.NET server controls to a data service. To do this, they used an ASP.NET

@]p]Oanre_a@]p]Okqn_a server control that has built- in binding features. The control operates in a fashion similar to the LINQ to SQL ASP.NET data source and can be used to cut down development time. The team has promised to release this control in the near future.

**Summary**

The future of computing will involve many changes over the coming years, with an increasing set of systems being placed in the cloud. ADO.NET Data Services will play an important role as the technology that will link the cloud to RIAs that will be written in technologies such AS3ILVERLIGHTAND!*!84HISPROGRAMMINGMODELISCOMPLETELYDIFFERENTFROMWHATALOTOF

developers are used to. We would suggest that you keep checking on the progress of the next version of the Entity Framework, Olso, and SQL Server Data Services.

We hope that this book has provided you with a grounding in many new and different technologies and how these operate with ADO.NET Data Services. Happy coding!

Index

**Special Characters**

overview, 46–48

= (equals sign), 62

service description, 52–53

400 status code, 118

assemblies, 72–75

401 status code, 118

Atom, 14–17

404 status code, 118

batching, 103–106

405 status code, 118

building client in Silverlight, 248–255

413 status code, 118

client support

asynchronous actions, 94–95

**A**

CRUD operations, 90–92

ABC (address, binding, and contract), 7

DataServiceContext class, 81–82

Accept header, 18

DataServiceQuery class, 82–83

ACE (Authority, Container, and Entity)

entities, 92–93

concept, 298

lazy loading, 93–94

Action header, 7, 10

LINQ support, 88–89

ActiveDirectoryMembershipProvider object,

local client types, creating, 83–88

175

overview, 18, 80–81

adapters, 263–270

TryGetEntity method, 96

Add Service Reference feature, 82–83, 164,

TryGetUri method, 96

166, 783

CLR classes, surfacing custom data

Add Silverlight Application dialog box, 248

sources using, 67–70

AddBindingParameters( ) method, 274

concurrency, implementing, 106–111

Added entity, 91

data interceptors, 99–101

AddLink method, 90

data representations, 54–55

AddObject method, 90–91

debugging using Fiddler, 75–79

AddPin( ) method, 198

environment, setting up

AddQueryOption object, 82

development approach, 32–40

AddReferenceToCollection method, 142, 144

overview, 31

address, binding, and contract (ABC), 7

trying new data service, 40–45

Address property, 109

Visual Studio 2008 components, 31

Address type, 42–44, 49, 59

error handling, 115–118

addressability, 30

hosting, 18, 64–66

addresses, 7–8

JSON, 14–17

addressing

LINQ, 21–24

entities, 48–50

mashups

entity associations, 51–52

block development, 206–214

entity keys, 50–51

Enterprise, 232

overview, 46–48

environments, 198–201

REST versus WS-* services, 20

intersecting data, 198

service description, 52–53

overview, 195

AddTo[Entity] method, 84, 91

Popfly, 202–205, 214–217

addUser( ) method, 28

restaurant rating, 217

ADO.NET Data Services

sources of, 197

addressing data

object orientation concept, 4–5

entities, 48–50

overview, 3, 25–26, 71–72

entity associations, 51–52

queries, formulating

entity keys, 50–51

expanding related data, 57–61

filtering, 61–64

**305**

**306**

NINDEX

overview, 55

<asp:Login /> control, 158

page operations, 56–57

<asp:Menu /> control, 158

sorting data, 56

ASP.NET AJAX

RESTful services, 5–6, 29–30

client-side model

scalar values, 97–99

calling ADO.NET Data Services using,

securing services, 111–115

179–180

service operations, 101–102

data binding, 180–187

service orientation concept, 5

namespaces, 177–178

set-based logic concept, 3–4

overview, 176–177

SOAP standard, 19–20

public and private services, 187–191

universal service contracts, 13–14

retail mode, 178–179

WCF, 6–12

script manager control, 178

Web services, 26–29

evolution of web applications, 155–157

WS-* standard, 19–20

mixing client and server models, 192

ADO.NET Entity Framework, 32, 300–301

overview, 155

ADO.NET Entity Framework data layer, 165

security, 175–176

advanced block configuration mode, 204

server-side model

AfterReceiveReply( ) method, 275

controls, 158

Aggregator pattern, 259

data binding, 161–162

AJAX (Asynchronous JavaScript and XML).

forms, 159

*See also* ASP.NET AJAX

overview, 157–158

calling ADO.NET Data Services using,

page life cycle, 160–161

179–180

postbacks, 159, 162–163

data binding, 180–187

state management, 159–160

mixing client with server model, 192

using ADO.NET Data Services with,

namespaces, 177–178

163–174

overview, 157, 176–177

ASP.NET DataServiceDataSource server

public and private services, 187–191

control, 304

retail mode, 178–179

<asp:TreeView /> control, 158

script manager control, 178

assemblies, 72–75

AJAX Control Toolkit, 192

Astoria vNext, 301–304

AJAX Library, 157, 176–180, 182, 296

async method, 214

alert( ) function, 214

AsyncCallback delegate, 243

All permission, 112, 114

Asynchronous JavaScript and XML (AJAX).

AllRead permission, 112, 114

*See* AJAX

AllWrite permission, 112

Asynchronous pattern, 94–95, 242

Amazon, 291–293

Atom, 14–17, 75, 302

Amazon Elastic Compute Cloud (EC2),

Atom Publishing Protocol (AtomPub), 75, 99,

292–293

295

Amazon Simple Storage Service (S3), 292

Attached Properties feature, 238

Amazon SimpleDB, 293

AttachEvent method, 246

App_Data folder, 125, 165

AttachLink method, 90

app.config file, 127, 132

AttachTo method, 90, 92

AppDomain, 11

authentication, 111, 175–176

AppendOnly option, 81–83

Authority, Container, and Entity (ACE)

ApplyDispatchBehavior( ) method, 274

concept, 298

Apress.Data.Services.CustomerService.

authorization, 111, 175–176

ServiceImplementation.

AutoGenerateColumns property, 251

CustomerManagement class, 126

Apress.Data.Services.CustomerService.sln

**B**

folder, 125

BAM (Business Activity Monitoring), 258

args exception parameter, 116

bandwidth, 236

Arithmetic option, 63

BasicHttpBinding class, 10, 123, 126, 269

<asp:Button /> control, 158

$batch query operation, 103

<asp:GridView /> control, 158

batching, 72, 103–106

<asp:Label /> control, 158

Beckner, Mark, 259

<asp:ListView /> control, 158

BeforeSendRequest( ) method, 275

NINDEX

**307**

BeginExecute( ) method, 95, 243

CheckBox control, 239

BehaviorExtensionElement, 272–274

CIDX standard, 261

behaviors, 271

City property, 109

BehaviorType property, 272

ClearChanges method, 142, 144

BidNearBy mashup, 195

Client folder, 125

binding elements, 270

clientaccesspolicy.xml file, 245

bindings, 7, 8–10

ClientBin folder, 248

BizTalk 2006 R2, 264–266

Client.cs file, 164

BizTalk 2009, 266

clients

BizTalk Adapter Pack 1.0, 264

overview, 5, 12–18

BizTalk Mapper, 258

support

BizTalk Server

asynchronous actions, 94–95

adapters, 266–270

CRUD operations, 90–92

configuring, 264–266

DataServiceContext class, 81–82

overview, 257

DataServiceQuery class, 82–83

reasons for using, 257–264

entities, 92–93

Version 1.0, 299

lazy loading, 93–94

WCF-Custom adapter

LINQ support, 88–89

binding behavior, 272–277

local client types, creating, 83–88

installing service application, 282

overview, 80–81

overview, 270–272

TryGetEntity method, 96

testing data service endpoint, 279–282

TryGetUri method, 96

<block> node, 209

client-side model, ASP.NET and AJAX

BlockDefinition.xsd file, 208

calling ADO.NET Data Services using,

blocks

179–180

data services, 215–217

data binding, 180–187

handling errors, 214

mixing with server model, 192

Hello World block, 206–208

namespaces, 177–178

JavaScript class definition, 211–214

overview, 176–177

Microsoft Popfly, 202

public and private services, 187–191

overview, 206

retail mode, 178–179

XML definition files, 208–211

script manager control, 178

bookFlight( ) method, 28

cloud computing

breakpoints, 75, 89, 186

ADO.NET Data Services and, 295–296

bridges, 188

Amazon, 292–293

Bridge.svc host file, 188

benefits of, 288–289

browser-compatibility layer, 176

drawbacks of, 289–290

Business Activity Monitoring (BAM), 258

Google, 291–292

Business Components folder, 125

IBM, 291

business rules engine, 258

Microsoft, 294

Button control, 239, 251–252

overview, 285, 288

Buyer class, 4

Salesforce.com, 293

Yahoo, 292

**C**

CLR classes, 33, 67–70

C#, 237, 246

Coalesce function, 64

C# ASP.NET Web Site project, 35

code-behind (code-beside) files, 157,

Cache method, 159

159–160, 162–163, 204, 237–238

callMode attribute, 209

CodePlex, 73, 80, 181–182, 192

Canvas control, 239

CodeSmith tool, 47

Cascading Style Sheets (CSS), 155

Collection<T> type, 242

Category entity permissions, 113

collections, binding to, 241–242

change interceptors, 100–101

Color property, 89

[ChangeInterceptor] attribute, 99

compiled code, 237

ChangeSetOperations object, 105

Conceptual Schema Definition Language

ChangeSetResponses object, 105

(CSDL), 30, 83

channel stack, 8

concurrency, 72, 106–111

ChannelDispatcher class, 10

consuming services, 242–245

**308**

NINDEX

ContentAccount table, 37

data sources

ContentType property, 275

control model, 162

contracts, 7, 10, 290

surfacing custom

control tree, 158

using CLR classes, 33, 67–70

Cookie method, 159

using IQueryable<t> custom provider,

Create, Read, Update, and Delete (CRUD)

33–40

operations, 10, 46, 90–92

Data Transfer Object (DTO) pattern, 122

Create, Update, and Delete (CUD)

data type literals, 62

operations, 71

<data> parameter, 215

$create function, 178

DataBind method, 161, 241

CreateBehavior( ) method, 272

DataBoundControl control, 161

CreateQuery<T> query, 82

DataContext class, 135, 141, 144

CreateResource method, 142, 145

DataContext property, 241

cross-domain requests, 187, 245

DataContractJsonSerializer class, 245

crossdomain.xml file, 245

datagram messaging, 7

CRUD (Create, Read, Update, and Delete)

DataGrid control, 238, 241, 243, 248, 251, 254

operations, 10, 46, 90–92

DataItemIndex property, 172

CSDL (Conceptual Schema Definition

DataKeys array, 172

Language), 30, 83

DataList control, 161

CSS (Cascading Style Sheets), 155

DataModel class, 68

CSS Control Adapters, 158

DataService<T> class, 14, 21, 24, 69, 72

CUD (Create, Update, and Delete)

DataServiceContext class, 80–82, 84, 90, 92,

operations, 71

94, 112

customBinding option, 270

DataServiceDataSource server control, 304

CustomDataSource project, 67

DataServiceException object, 115, 165

Customer abstract class, 4

DataServiceHost class, 11, 72

customer object, 92, 172

DataServiceHost<T> class, 18

customer service

DataServiceHostFactory class, 11, 72

drivers for REST support in

[DataServiceKey] attribute, 69, 81

endpoints, 135–140

DataServiceQuery class, 80, 82–84, 95

overview, 128

DataService.query method, 179–180

refactoring, 128–135

DataServiceQueryT type, 243

write operations, 141–150

DataServiceQuery<Customer> class, 89

legacy, 122–127

DataServiceRequestException object, 172

Customer table, 4

DataServiceResponse object, 90

CustomerCustomerDemo table, 37

DataSource property, 161

Customers database, 125

DataSourceID property, 161

Customers entity set, 99

DataSvcUtil tool, 53, 82–84, 164

Customers object, 30, 35, 40–41, 48–51,

DataSvcUtil.exe file, 18

55–59, 61–62, 64, 85

Date option, 63

CustomerServiceDuring folder, 130

DbCommand object, 122

CustomerServiceExercise41 folder, 125

DbDataReader object, 122

Customers.mdf database file, 125

debugging

Customer.svc file, 125–126, 135

ADO.NET Data Services, 75–79

overview, 71

**D**

Popfly, 224

DaaS (Data as a Service), 288

Silverlight code, 248–255

data access layer (DAL), 122

deferred execution, 23

Data Access Layer folders, 125

dehydrating, 263

Data as a Service (DaaS), 288

DELETE operator, 28, 75

data binding, 161–162, 180–187, 240–242

Deleted entity, 91

data interceptors, 71, 99–101

DeleteLink method, 90, 93

data retrieval methods, 214–215

DeleteObject method, 90, 92

data service endpoints, 11, 135–140, 279–282

DeleteProduct operation, 5

data service URLs, 40

DeleteResource method, 142, 145

Data Services. *See* ADO.NET Data Services

deleteUser( ) method, 28

NINDEX

**309**

desc keyword, 56

exceptions

Detach method, 90

handled, 115–116

Detached entity, 91

unhandled, 116–117

DetachLink method, 90, 93

Execute<T> query, 82

disposal system, 176

ExecuteBatch method, 103

div element, 182–185

ExecuteSearch method, 252

Document Object Model (DOM), 155

$expand query operation, 26, 55, 57, 61, 93,

Download as a Windows Vista Gadget option,

96, 103, 113, 114, 219

205

expanding related data, 57–61

DTO (Data Transfer Object) pattern, 122

Expression Blend 2 SP1, 237

dynamic SQL, 128

expression tree, 100

Extensible Stylesheet Language

**E**

Transformations (XSLT), 261

EAI (Enterprise Application Integration) tool,

Extension methods, 21

257

eBay, 197

**F**

EC2 (Amazon Elastic Compute Cloud),

<feed> node, 43

292–293

feeds, 302

eDesk Online, 296

Fiddler web debugging proxy, 71, 75–79

EDM (Entity Data Model), 30, 287

Fielding, Roy Thomas, 5, 29

Elastic Compute Cloud (EC2), 292–293

FILE adapter, 264

Electronic Data Interchange (EDI) format,

filter expression, 99

261

$filter query operation, 26, 30, 55, 61–62, 64,

Elipse control, 240

219

E-mail the mashup option, 205

filtering, 61–64

Embed the mashup option, 205

FindControl method, 172

encoding, 20

FirstOrDefault( ) method, 92

EndExecute method, 243

Fixed property, 108

endpoints, 11, 135–140, 279–282

forms, 159

end-system format, 259

Forms authentication, 175

enriched data source plug-in, 301–302

friendly feeds, 302

Enterprise 2.0, 232

FTP adapter, 264

Enterprise Application Integration (EAI) tool,

257

**G**

Enterprise mashups, 232–233

GAC (Global Assembly Cache), 272, 277

entities (resources), 48–50, 92–93

Gender entity, 172

entity associations (resource navigations),

Generic contracts, 281

51–52

Geographically Encoded Objects for RSS

Entity Data Model (EDM), 30, 287

(GeoRSS) feeds, 302

Entity Framework, 32, 300–301

GetCustomerById service operation, 127

Entity Framework Object Services, 32

GetCustomersByLastname operation, 189

entity keys (resource keys), 50–51

GetCustomersByLastname service operation,

entity objects, 122

127

entity sets, 40

getElementById( ) method, 178, 246, 247

Entity SQL (E-SQL), 23

getFlightDetails( ) method, 28

Entity Tag (ETag), 72, 106

getHttpResponse( ) method, 214–215

EntitySetRights permissions, 112

GetProductById operation, 5

Enumerable class, 22–23

GetProperty method, 246

environmental impact, 289

GetResource method, 142, 145

environment.output(“<text>”) function, 214

GetStyleAttribute method, 246

equals sign (=), 62

getText( ) method, 214

error handling, 72, 101, 115–118, 214

getUser( ) method, 28

E-SQL (Entity SQL), 23

GetValue method, 142, 144, 146

ETag (Entity Tag), 72, 106

getXml( ) method, 214–215

[ETag] attribute, 108

Global Assembly Cache (GAC), 272, 277

EventHandler<HtmlEventArgs> delegate, 246

Google Apps, 291

**310**

NINDEX

Google Base, 199

IEndPointBehavior interface, 274–275

Google cloud computing, 291–292

IEnumerable<T> class, 22, 89, 161, 243

Google Docs, 291

[IgnoreProperties] attribute, 113

Google Gmail, 291

iGoogle, 196

Google Maps, 197

IIS (Internet Information Server), 32, 64–66

Google Mashup Editor, 199

impedance mismatch, 4

Google Picasa, 197

[in] parameters, 102

Google Search, 197

Inductee class, 67–70

Grid control, 238–239, 250–251

Init event, 161

GridView control, 158, 161–162

InitComplete event, 161

GROUPBY statement, 88

initialize function, 212

Grouping option, 63

InitializeService( ) method, 37, 61, 112, 117

InitializeService method, 14

**H**

INotifyCollectionChanged interface, 241

Hadley, Marc, 53

INotifyPropertyChanged class, 85

HandleException method, 116

INotifyPropertyCollectionChanged class, 85

Height property, 250

input controls, 239

Hello World block, 206–208

input points, 202

hiding sensitive data, 113

input values, 198

HIPAA standard, 261

<inputs> parent node, 209

host authentication, 111–112

installing

hosting endpoints, 11

BizTalk 2006 R2, 265–266

hosting services, 18

BizTalk service application, 282

HTML (Hypertext Markup Language), 97–98,

Silverlight 2.0, 202

155, 235, 236

Visual Studio 2005, 265

HTML DOM, 246–247

Integrated Windows authentication option, 66

HTML ID attributes, 192

IntelliSense, 157, 165, 199, 205, 212

HtmlDocument object, 246

intercepting data, 114

HtmlPage.RegisterScriptableObject method,

Internet Information Server (IIS), 32, 64–66

247

intersecting data, 198

HtmlPage.Window.Invoke method, 247

IQueryable<T> class, 14, 21, 23, 32–40, 67–69,

HTTP (Hypertext Transfer Protocol)

89, 102, 129, 135

Accept headers, 55

IRequestHandler box, 14, 21

BizTalk adapter, 264

IsNull function, 64

overview, 7, 156

ItemsControl control, 241

REST, 30

IUpdatable interface, 32–33, 90, 129, 135, 141,

status code mapping, 118

144

verbs, 6, 10, 27–28, 76–79, 159, 268, 287

HTTP 1.1 specification, 72, 106

**J**

HttpRequestMessageProperty, 275

JavaScript, 206, 211–214, 247–248

httpTransport element, 271

JOIN statement, 88

HttpVerbBehavior class, 272

joining sources, 198

HttpWebRequest class, 80, 244

JSON, 14–17, 302

Hypertext Markup Language (HTML), 97–98,

155, 235, 236

**K**

Hypertext Transfer Protocol. *See* HTTP

<key> parameter, 215

Kothari, Nikhil, 178

**I**

IAsyncResult type, 243

**L**

IBM Blue Cloud, 291

lambda expressions, 21, 99–100

IBM DB2 adapter, 264

Language Integrated Query (LINQ), 3, 21–24,

IClientMessageInspector interface, 274–277

88–89, 287

ICredentials interface, 112

layout controls, 239

ID property, 81

lazy loading, 93–94

<id> node, 43

LDAP (Lightweight Directory Access

IDataServiceConfiguration object, 61

Protocol), 33

NINDEX

**311**

legacy customer service, 122–127

Method property, 275

light bulb icon, 202

Microsoft AJAX Library, 157, 176–180, 182,

Lightweight Directory Access Protocol

296

(LDAP), 33

Microsoft BizTalk Server. *See* BizTalk Server

Line control, 240

Microsoft cloud computing, 294

line of business (LOB) systems, 232, 257

Microsoft Patterns & Practices group, 124

$links keyword, 52

Microsoft Popfly, 200–206, 214–215, 231

LINQ (Language Integrated Query), 3, 21–24,

Microsoft SQL Server Data Services (SSDS),

88–89, 287

297–299, 303–304

LINQ to Data Services, 18

Microsoft Synchronization Framework

LINQ to Dataset, 21, 88

(MSF), 296

LINQ to Entities, 5, 21–24, 35, 88

Microsoft Virtual Earth, 197, 217, 230, 302

LINQ to LDAP, 21, 23

Microsoft Windows Activation Services

LINQ to Objects, 4, 21–22

(WAS), 11

LINQ to REST, 89

Microsoft Windows authentication, 175

LINQ to SQL, 4, 21, 23–24, 32–34, 129,

Microsoft Windows Azure, 291

131–132, 135–137, 141, 144

Microsoft Windows Communication

LINQ to XML, 4, 21–22, 88

Foundation (WCF), 5, 6–12

ListBox control, 239, 241

Microsoft Windows Forms, 73, 80

listUsers( ) method, 28

Microsoft Windows Live, 196–197, 202, 205,

ListView control, 161

295

Load event, 161

Microsoft Windows Presentation Foundation

LoadComplete event, 161

(WPF), 236

LoadProperty( ) method, 94

Microsoft Windows Server 2008, 11

LOB (line of business) systems, 232, 257

Microsoft Windows SharePoint Services, 233,

local client types, 83–88

264

Logical option, 63

MIME type, 72, 97, 105, 214

Login control, 175

Modified entity, 91

MSF (Microsoft Synchronization

**M**

Framework), 296

machine.config file, 179, 270

multi-tenancy, 303–304

managed code, 246–248

MyDataModel class, 68–69

mapping (transformations), 261

mashups

**N**

Data Services

Name property, 49, 238

block development, 206–214

names string array, 22

Enterprise, 232

namespaces, AJAX, 177–178

environments, 198–201

navigating relationships, 44

intersecting data, 198

Navigation property, 40

overview, 195

.NET 3.5, 3–4, 7–8, 21, 31, 157

restaurant rating, 217–224

.NET Framework 4.0

sources of, 197

consuming data services using client, 87

using Popfly, 202–205, 214–217

exposing APIs through ADO.NET Data

environments, 198–201

Services

intersecting data, 198

drivers for REST support in customer

Microsoft Popfly, 204

service, 128, 150

Math option, 63

legacy customer service, 122–127

MaxExpandCount property, 61

overview, 121

MaxExpandDepth property, 61

Oslo project, 299

membership provider, 158, 175

NetTcpBinding class, 11

MergeOption property, 81, 82

NHibernate, 6

Message Exchange Pattern capability, 20

None permission, 112, 114

MessageBox database, 259, 278

NorthwindDataService virtual directory, 66

messaging protocols, 258, 261

NorthwindEntities class, 84

__metadata property, 108

NorthwindService folder, 35

$metadata query string, 53

NotImplementedException, 243

**312**

NINDEX

NoTracking option, 81–82

Profile method, 159

nouns, 5

Program.cs class, 80

ProgrammableWeb web site, 195, 197

**O**

prototype functions, 211

object orientation concept, 3–5

proxy, 5

object relational mapping (ORM), 300

pseudo object-oriented model, 176

ObjectContext type, 80

public method, 101

ObjectDataSource control, 161

publish-and-subscribe architecture, 259–260

ObjectQuery type, 80

PUT operator, 75

ObjectStateManager object, 81, 82, 93

ObservableCollection<T> class, 242

**Q**

offline ADO.NET Data Services, 303

queries

OneTime binding, 241

formulating

OneWay binding, 241

expanding related data, 57–61

OnSearchComplete method, 253

filtering, 61–64

<operations> node, 209

overview, 55

orchestrations, 258, 262–263

page operations, 56–57

$orderby query operation, 26, 30, 55–57, 62, 96

sorting data, 56

Orders object, 30, 35, 41, 48–49, 51, 55–61, 64

multiple entities, 42–43

Orders/Order_Details parameter, 61

single entity responses, 43–44

Orientation property, 239

query interceptors, 99–100

ORM (object relational mapping), 300

query operators, 21

Oslo project, 294, 299–300

Queryable class, 23

output points, 202

[QueryInterceptor] attribute, 99

output values, 198

QueryOperations object, 105

<outputs> parent node, 210

QueryResponses object, 105

OverwriteChanges option, 81–82

QueryString method, 159

**P**

**R**

Page class, 158

Radio Frequency Identification (RFID)

page life cycle, 160–161

protocol, 259

Page object, 160

RadioButton control, 239

page operations, 56–57

RDBMS (Relational Database Management

pageLoad( ) function, 177

System), 297

Page.xaml file, 238, 249, 251

ReaderQuotas subelement, 270

paging function, 55

ReadMultiple permission, 112, 114

partial postbacks, 162–163

ReadSingle permission, 112, 114

Passport authentication, 111, 175

Rectangle control, 240

Path control, 240

refactored customer service

Patterns & Practices group, 124

adding endpoints to, 135–140

PersistCustomer service operation, 127

overview, 128–135

PersistProduct operation, 5

rehydrating, 263

pipelines, 262

Relational Database Management System

pipes, 201

(RDBMS), 297

Plain Old CLR Types (POCO), 81, 300

relationships, 30, 44

Popfly, 200–206, 214–215, 231

reliability, cloud computing, 290

POST operator, 75

RemoveReferenceFromCollection method,

PostalCode property, 109

142, 146

postbacks, 159, 162–163

representational state transfer. *See* REST

POX services, 244–245

Request Builder, 76–78, 110

PreInit event, 161

request.GetResponse stream, 80

PreLoad event, 161

required attribute, 209

PreRender event, 161

ResetResource method, 142, 146

PreserveChanges option, 81–82

ResolveResource method, 142, 147

Price property, 89

Resource association set, 48

ProcessRequestForMessage operation, 14,

Resource complex type, 48

21, 24

Resource container, 48

NINDEX

**313**

Resource key, 48

ScrollBar control, 239

resource keys (entity keys), 50–51

SearchForAddressByZipCode

Resource namespace, 48

AndBusinessType( ) method, 198

Resource navigation property, 48

security

resource navigations (entity associations),

ASP.NET, 175–176

51–52

cloud computing, 290

Resource property, 48

REST, 20

Resource set, 48

services, 72, 111–115

Resource type, 48

select expressions, 89

Resource-Oriented Architecture, 29

SELECT statement, 88

resources

serialization, 10

defined, 30

server-side model, ASP.NET

entities, 48–50, 92–93

controls, 158

utilization, 289

data binding, 161–162

visibility, 112–113

forms, 159

REST (representational state transfer)

mixing with client model, 192

architecture, 19–20

overview, 157–158

consuming services, 244–245

page life cycle, 160–161

drivers for, in customer service

postbacks, 159, 162–163

endpoints, 135–140

state management, 159–160

overview, 128

UpdatePanel control, 162–163

refactoring, 128–135

using ADO.NET Data Services with,

write operations, 141–150

163–174

overview, 5–6, 29–30

service broker topology, 8

restaurant rating mashup

service description, 52–53

creating, 228–230

Service Factory pattern, 124

data services block, 219–224

Service folder, 125

hosting, 231

service intermediary, 7

overview, 218

Service Level Agreement (SLA), 290

User Input block, 224–228

service operations, 72, 114–115

RestaurantRatingDataServices property, 229

service orientation concept, 3, 5

retail mode, 178–179

[ServiceBehavior] attribute, 117

RFID (Radio Frequency Identification)

<%@ ServiceHost %> page declaration, 126

protocol, 259

ServiceHost class, 11

rich client support, 287

ServiceHostFactory class, 11

Rich Internet Applications (RIAs), 71, 236

ServiceOperationRights permissions, 114

ripping code, 205

service-oriented architecture (SOA), 5

RoleProvider control, 176

ServiceReferences.ClientConfig file, 242

Roles control, 176

services, defined, 5

RosettaNet standard, 261

Session method, 159

set-based logic concept, 3–4

**S**

SetLink method, 90, 93

S3 (Amazon Simple Storage Service), 292

SetProperty method, 246

SaaS (Software as a Service), 288

SetReference method, 142, 147

Salesforce.com, 291, 293

SetStyleAttribute method, 246

Salutation entity, 172

SetValue method, 142, 147

SaveChanges( ) method, 90–92, 103, 142, 147,

SGML, 26

150, 172

shape controls, 240

SaveUser( ) method, 28–29

Share on Facebook, Diggit, Reddit option,

scalar values, 71, 97–99

205

Scatter-Gather pattern, 259

SharePoint, 233, 264

schema designer, 258

Silverlight 2.0

scope, 28–29

consuming services, 242–245

script manager control, 178

controls, 237–240

Script#, 178–179

data binding, 240–242

[ScriptableType] attribute, 247

debugging, 248–255

ScriptManager control, 157, 162

installing, 202

**314**

NINDEX

overview, 235–237

svcutil.exe tool, 12

web page interoperability, 246–248

SWIFT standard, 261

Silverlight Tools for Visual Studio 2008 SP1,

Sys.Application class, 177

235, 237

Sys.Component class, 177–178

simple block configuration mode, 203

Sys.Data.DataService client library, 180

Simple Object Access Protocol. *See* SOAP

Sys.Data.DataService object, 179

Simple Storage Service (S3), 292

Sys.Data.DataService.* assembly, 73

SimpleDB, 293

Sys.Debug class, 177

[SingleResult] attribute, 114

Sys.Net.WebRequest class, 177, 179

$skip query operation, 26, 30, 55–57

Sys.Serialization.JavaScriptSerializer class,

SLA (Service Level Agreement), 290

177

Slider control, 239

Sys.Services.AuthenticationService class, 177

SOA (service-oriented architecture), 5

Sys.Services.ProfileService class, 177

SOAP (Simple Object Access Protocol)

Sys.StringBuilder class, 177

BizTalk adapter, 264

System.Collections.ObjectModel.

consuming services, 242

ObservableCollectionT class, 242

exposing services through ADO.NET Data

System.Data.DataServices.Client.* assembly,

Services

93

drivers for REST support in customer

System.Data.Services.* assembly, 73

service, 128–150

System.Data.Services.Client assembly, 164,

legacy customer service, 122–127

243

overview, 121

System.Data.Services.Client.* assembly, 73,

overview, 7, 19–20, 26

80, 90

verbs, 27

System.Data.Services.Common.* assembly, 73

SOAPMethodName header, 27–28

System.Data.Services.Design.* assembly, 73

Software as a Service (SaaS), 288

System.Data.Services.Internal.* assembly, 73

Solution Explorer, 36, 38–39, 65, 67–69

System.IO library, 80

sorting data, 55–56

System.Linq namespace, 21

Source property, 241

System.Messaging namespace, 6

SourceProperty parameter, 93

System.Net library, 80

speed, cloud computing, 290

System.Net namespace, 164

SQL (Structured Query Language), 3

system.serviceModel file, 126

SQL adapter, 264

System.ServiceModel namespace, 237

SQL Server Data Services (SSDS), 297–299,

System.ServiceModel.Activation.

303–304

WebScriptServiceHostFactory file,

SqlDataSource control, 161

188

SqlMembershipProvider object, 175

System.Windows.Browser namespace, 246

SqlRoleProvider implementation, 176

System.Windows.Controls namespace, 237

SQOs (Standard Query Operators), 88

System.Windows.Controls.Control class, 238

SSDS (SQL Server Data Services), 297–299,

System.Windows.Controls.ItemsControl

303–304

class, 241

StackPanel control, 239

System.Windows.Controls.Panel base class,

Standard Query Operators (SQOs), 88

239

state management, 159–160

System.Windows.Controls.Shape base class,

statelessness, 30

240

status codes (400, 401, 404, 405, 413), 118

System.Windows.FrameworkElement base

String class, 21

class, 240

String option, 63

System.Windows.FrameworkTemplate class,

Structured Query Language (SQL), 3

242

/Suppliers directory, 42–46

System.Xml library, 80

Suppliers object, 35, 41–46, 48, 50, 53, 109

System.Xml.Serialization.XmlSerializer class,

surfacing custom data sources

244

using CLR classes, 33, 67–70

Sys.UI.Behavior class, 177

using IQueryable<t> custom provider,

Sys.UI.Control class, 177

33–40

Sys.UI.DomElement class, 177

SVC format, 11

Sys.UI.Template class, 181

NINDEX

**315**

**T**

Visual Studio 10, 299

TabControl control, 241

Visual Studio 2005, 265

Table<T> class, 23

Visual Studio 2008, 31, 207–208

TCP/IP, 5–6, 8, 20

Visual Studio Web Development Server., 11,

TextBox control, 239, 241, 251

18, 64, 76, 79, 103

textMessageEncoding element, 271

**W**

ToArray( ) method, 22–23

$top query operation, 26, 30, 55–57

WADL (Web Application Description

toString( ) method, 213

Language), 52–53

ToStringArray( ) method, 21

WAS (Windows Activation Services), 11

Transact SQL (T-SQL), 23

WCF (Windows Communication

transformations (mapping), 261

Foundation), 5, 6–12

try...catch block, 172

WCF adapters, 264, 268

TryGetEntity method, 96

WCF Net TCP port, 279

TryGetUri method, 96

WCF SOAP service, 124

T-SQL (Transact SQL), 23

WCF Wizards, 258

TwoWay binding, 241

Web 2.0, 288

Type promotion option, 63

Web Application Description Language

<typename> ID property, 81

(WADL), 52–53

web page interoperability, 246–248

**U**

Web Service Definition Language (WSDL),

UDDI (Universal Description Discovery

10, 52

Integration), 233

web services, 26–29, 258

Unchanged entity, 91

Web Services 3.0, 27

Unified Modeling Language (UML), 283

WebClient class, 18, 164, 244

Uniform Resource Indicator (URI), 6

web.config file, 32, 36, 117, 125–126, 132, 137

Uniform Resource Locator (URL), 7

WebException.Response permission, 117

Uniform Resource Name (URN), 7

WebGet class, 10

Universal Description Discovery Integration

[WebGet] attribute, 101–102, 189

(UDDI), 233

WebHttpBinding class, 8, 10, 13, 188

universal service contracts, 13–14

WebInvoke class, 10

Unload event, 161

[WebInvoke] attribute, 101–102, 189

update panels, 162

WebRequest class, 164

UpdateObject( ) method, 90, 92, 172

What You See Is What You Get (WYSIWYG)

UpdateOperations enumeration, 100

visual interfaces, 198

UpdatePanel control, 162–163

Where( ) method, 22–23

Updating event handler, 172

WHERE statement, 88

URI (Uniform Resource Indicator), 6

whitespace, 178–179

UriTemplate class, 10, 13

Windows Activation Services (WAS), 11

URL (Uniform Resource Locator), 7

Windows authentication, 175

URL queries, 287

Windows Communication Foundation

URN (Uniform Resource Name), 7

(WCF), 5, 6–12

User Input block, 224–228

Windows Forms, 73, 80

Windows Live, 196–197, 202, 205, 295

**V**

Windows Presentation Foundation (WPF),

Validate( ) method, 274

236

$value operator, 97

Windows Server 2008, 11

var keyword, 23

Windows SharePoint Services, 233, 264

VB .NET, 237

WPF (Windows Presentation Foundation),

Vendor class, 4

236

VerbMessageInspector, 272

wrench icon, 202

verbs, defined, 5

write operations, 141–150

ViewState method, 159–160

WriteAppend permission, 112

Virtual Earth, 197, 217, 230, 302

WriteDelete permission, 112

visual designer, 23

WriteUpdate permission, 112

Visual Fusion Server tool, 233

WS-* standard, 19–20

**316**

NINDEX

WS-Addressing, 8, 20

xmlResult document, 80

WSDL (Web Service Definition Language),

XPath, 80

10, 52

XSDs (XML Schema Definitions), 10

WsHttpBinding binding, 8, 11

XSLT (Extensible Stylesheet Language

WSHttpBinding WCF-WSHTTP adapter, 269

Transformations), 261

WS-ReliableMessaging, 8, 20

WYSIWYG (What You See Is What You Get)

**Y**

visual interfaces, 198

Yahoo cloud computing, 291–292

Yahoo Flickr, 197

**X**

Yahoo Geocoding properties, 230

“X” icon, 202

Yahoo Pipes, 201

XAML, 236–237

Yahoo Search, 197

XML files, 204, 206, 208–211

Yahoo Shopping, 197

XML Schema Definitions (XSDs), 10

YouTube, 197

XMLHTTP, 156, 176

# Document Outline

*   [PART 1: ADO.NET Data Service Fundamentals](#index_split_000.html#p9)
    *   [CHAPTER 1: The Foundations of ADO.NET Data Services](#index_split_000.html#p10)
        *   [The Concept of Set-Based Logic](#index_split_000.html#p10)
        *   [The Concept of Object Orientation](#index_split_000.html#p11)
        *   [The Concept of Service Orientation](#index_split_000.html#p12)
        *   [RESTful Thinking](#index_split_000.html#p12)
        *   [The ABCs of Windows Communication Foundation](#index_split_000.html#p13)
        *   [Standing on the Shoulders of Giants](#index_split_000.html#p20)
        *   [Reports of My Death Have Been Greatly Exaggerated](#index_split_000.html#p26)
        *   [LINQ to Something](#index_split_000.html#p28)
        *   [Summary](#index_split_000.html#p31)
    *   [CHAPTER 2: Addressing RESTful ADO.NET Data Services](#index_split_000.html#p32)
        *   [Brief History of the Web Service](#index_split_000.html#p33)
        *   [What Makes a Service RESTful?](#index_split_000.html#p36)
        *   [Getting Started: Setting Up the Environment](#index_split_000.html#p38)
        *   [Addressing Data](#index_split_000.html#p53)
        *   [Data Representations](#index_split_000.html#p61)
        *   [Formulating Queries](#index_split_000.html#p62)
        *   [Hosting Data Services](#index_split_000.html#p71)
        *   [Surfacing Custom Data Sources Using CLR Classes](#index_split_000.html#p74)
        *   [Summary](#index_split_000.html#p77)
    *   [CHAPTER 3: ADO.NET Data Services Development](#index_split_000.html#p78)
        *   [ADO.NET Data Services Assemblies](#index_split_000.html#p79)
        *   [Debugging Data Services Using Fiddler](#index_split_000.html#p82)
        *   [Client Support](#index_split_001.html#p87)
        *   [Scalar Values](#index_split_001.html#p104)
        *   [Data Interceptors](#index_split_001.html#p106)
        *   [Service Operations](#index_split_001.html#p108)
        *   [Batching](#index_split_001.html#p110)
        *   [Implementing Concurrency](#index_split_001.html#p113)
        *   [Securing Services](#index_split_001.html#p118)
        *   [Error Handling Support](#index_split_001.html#p122)
        *   [Summary](#index_split_001.html#p125)
*   [PART 2: ADO.NET Data Services in the Real World](#index_split_001.html#p126)
    *   [CHAPTER 4: Exposing Existing WCF SOAP Services and .NET APIs Through ADO.NET Data Services](#index_split_001.html#p127)
        *   [The Legacy Customer Service](#index_split_001.html#p128)
        *   [Drivers for REST Support in the Customer Service](#index_split_001.html#p134)
        *   [Summary](#index_split_001.html#p157)
*   [PART 3: ADO.NET Data Services from the Outside](#index_split_001.html#p158)
    *   [CHAPTER 5: ASP.NET and AJAX Solutions](#index_split_001.html#p160)
        *   [The Evolution of Web Applications](#index_split_001.html#p160)
        *   [The ASP.NET Server- Side Model](#index_split_001.html#p162)
        *   [ASP.NET Security](#index_split_002.html#p180)
        *   [The ASP.NET AJAX Client- Side Model](#index_split_002.html#p181)
        *   [Mixing ASP.NET Client and Server Models](#index_split_002.html#p197)
        *   [Summary](#index_split_002.html#p197)
    *   [CHAPTER 6: Mashing Up Data Services](#index_split_002.html#p199)
        *   [Let's Do the Mash](#index_split_002.html#p199)
        *   [Using Microsoft Popfly](#index_split_002.html#p206)
        *   [Block Development](#index_split_002.html#p210)
        *   [Developing Popfly Blocks with Data Services](#index_split_002.html#p218)
        *   [Creating a Restaurant Rating Mashup](#index_split_002.html#p221)
        *   [Enterprise Mashups](#index_split_002.html#p236)
        *   [Summary](#index_split_002.html#p237)
    *   [CHAPTER 7: Silverlight 2.0 Solutions](#index_split_002.html#p239)
        *   [The Web Application Spectrum](#index_split_002.html#p239)
        *   [Light Up the Web](#index_split_002.html#p240)
        *   [Silverlight Controls](#index_split_002.html#p241)
        *   [Data Binding](#index_split_002.html#p244)
        *   [Consuming Services](#index_split_002.html#p246)
        *   [Web Page Interoperability](#index_split_002.html#p250)
        *   [Debugging Silverlight Code](#index_split_002.html#p252)
        *   [Summary](#index_split_002.html#p260)
    *   [CHAPTER 8: Using ADO.NET Data Services with BizTalk](#index_split_002.html#p261)
        *   [Why BizTalk?](#index_split_002.html#p261)
        *   [Configuring Your Environment](#index_split_003.html#p268)
        *   [BizTalk and ADO.NET Data Services](#index_split_003.html#p270)
        *   [Summary](#index_split_003.html#p286)
*   [PART 4: The Future of ADO.NET Data Services](#index_split_003.html#p288)
    *   [CHAPTER 9: Conclusion](#index_split_003.html#p290)
        *   [Where Are We?](#index_split_003.html#p290)
        *   [Cloud Computing](#index_split_003.html#p291)
        *   [SQL Server Data Services](#index_split_003.html#p300)
        *   [Oslo](#index_split_003.html#p302)
        *   [Entity Framework V2.0](#index_split_003.html#p303)
        *   [Astoria vNext](#index_split_003.html#p304)
        *   [Summary](#index_split_003.html#p307)
*   [INDEX](#index_split_003.html#p308)
    *   [A](#index_split_003.html#p308)
    *   [B](#index_split_003.html#p309)
    *   [C](#index_split_003.html#p310)
    *   [D](#index_split_003.html#p311)
    *   [E](#index_split_003.html#p312)
    *   [F](#index_split_003.html#p312)
    *   [G](#index_split_003.html#p312)
    *   [H](#index_split_003.html#p313)
    *   [I](#index_split_003.html#p313)
    *   [J](#index_split_003.html#p313)
    *   [K](#index_split_003.html#p313)
    *   [L](#index_split_003.html#p313)
    *   [M](#index_split_003.html#p314)
    *   [N](#index_split_003.html#p314)
    *   [O](#index_split_003.html#p315)
    *   [P](#index_split_003.html#p315)
    *   [Q](#index_split_003.html#p315)
    *   [R](#index_split_003.html#p315)
    *   [S](#index_split_003.html#p316)
    *   [U](#index_split_003.html#p318)
    *   [V](#index_split_003.html#p318)
    *   [W](#index_split_003.html#p318)
    *   [X](#index_split_003.html#p319)
    *   [Y](#index_split_003.html#p319)******************