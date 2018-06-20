Welcome to the com.inova8.odata2sparql.v4 wiki!

Full technical details can be downloaded here:  http://inova8.com/bg_inova8.com/offerings/odata2sparql


{| align="center" style="border-spacing:0;width:7in;"
|-
| style="border:none;padding-top:0in;padding-bottom:0in;padding-left:0.1215in;padding-right:0.0799in;" | 
| style="border:none;padding-top:0in;padding-bottom:0.0799in;padding-left:0.0799in;padding-right:0.0799in;" | <span style="color:#575f6d;">OData</span><span style="color:#575f6d;">2SPARQL</span>
|-
| style="border:none;padding-top:0in;padding-bottom:0in;padding-left:0.1215in;padding-right:0.0799in;color:#fff39d;" | 
| style="border:none;padding-top:0in;padding-bottom:0.15in;padding-left:0.05in;padding-right:0in;" | 

<span style="color:#575f6d;">inova</span><span style="color:#fe8637;">8</span>



|-
| align=center style="background-color:#7598d9;border-top:none;border-bottom:none;border-left:none;border-right:6pt solid #ffffff;padding-top:0in;padding-bottom:0in;padding-left:0.1215in;padding-right:0.0799in;" | 
| style="background-color:#fe8637;border-top:none;border-bottom:none;border-left:6pt solid #ffffff;border-right:none;padding-top:0in;padding-bottom:0in;padding-left:0.15in;padding-right:0.0799in;" | <span style="color:#ffffff;">OData</span><span style="color:#ffffff;">2SPARQL: an OData service provider for any SPARQL endpoint.</span>
|-
| style="border:none;padding-top:0in;padding-bottom:0in;padding-left:0.1215in;padding-right:0.0799in;color:#ffffff;" | 
| style="border:none;padding-top:0.3in;padding-bottom:0in;padding-left:0.15in;padding-right:0.3in;" | 

<div style="color:#575f6d;"></div>
|-
|}
<div style="color:#fff39d;"></div>

'''OData2SPARQL '''

<div style="color:#000080;">Revision History:</div>


{| style="border-spacing:0;width:4.8875in;"
|- style="border:none;padding-top:0in;padding-bottom:0in;padding-left:0.075in;padding-right:0.075in;"
|| '''Date'''
| align=center| '''Version'''
|| '''Description'''
| align=center| '''Author'''
|- style="border:none;padding-top:0in;padding-bottom:0in;padding-left:0.075in;padding-right:0.075in;"
|| 14/11/2014
| align=center| 1.0
|| Initial Document
| align=center| PJL
|- style="border:none;padding-top:0in;padding-bottom:0in;padding-left:0.075in;padding-right:0.075in;"
|| 
| align=center| 2.0
|| Olingo revision
| align=center| PJL
|- style="border:none;padding-top:0in;padding-bottom:0in;padding-left:0.075in;padding-right:0.075in;"
|| 
| align=center| 3.0
|| Query generation anatomy
| align=center| PJL
|- style="border:none;padding-top:0in;padding-bottom:0in;padding-left:0.075in;padding-right:0.075in;"
|| 25/11/2016
| align=center| 4.0
|| Added Operation configuration
| align=center| PJL
|- style="border:none;padding-top:0in;padding-bottom:0in;padding-left:0.075in;padding-right:0.075in;"
|| 15/06/2017
| align=center| 4.1
|| Added application use issues
| align=center| PJL
|- style="border:none;padding-top:0in;padding-bottom:0in;padding-left:0.075in;padding-right:0.075in;"
|| 5/06/2017
| align=center| 4.2
|| BaseType

Web IDE description
| align=center| PJL
|- style="border:none;padding-top:0in;padding-bottom:0in;padding-left:0.075in;padding-right:0.075in;"
|| 18/07/2017
| align=center| 4.3
|| Added support for CRUD operation 
| align=center| PJL
|- style="border:none;padding-top:0in;padding-bottom:0in;padding-left:0.075in;padding-right:0.075in;"
|| 03/08/2017
| align=center| 4.4
|| Documented file locations and default cardinality rules
| align=center| PJL
|-
|}
<div style="text-align:center;color:#333333;"></div>

<div style="text-align:center;">'''© Copyright 2017, inova8 llc'''</div>

CONFIDENTIAL

The information contained herein is confidential and proprietary to Inova8 llc. It may not be disclosed or transferred, directly or indirectly, to any third party without the explicit written permission of Inova8 llc

All rights reserved. No part of this document may be reproduced, stored in a retrieval system, translated, or transmitted in any form or by any means, electronic, mechanical, photocopying, recording, or otherwise, without prior written permission of Inova8 llc.


OData2SPARQL

<div style="color:#e65b01;">'''Table of Contents'''</div><div style="color:#575f6d;">[[#Toc489521085|Why OData2SPARQL?]][[#Toc489521085|7]]</div>

<div style="margin-left:0.1in;margin-right:0in;">[[#Toc489521086|OData and SPARQL/RDF: Contradictory or Complimentary?]][[#Toc489521086|7]]</div>

<div style="margin-left:0.1in;margin-right:0in;">[[#Toc489521087|Benefits of OData2SPARQL proxy server]][[#Toc489521087|8]]</div>

<div style="margin-left:0.1in;margin-right:0in;">[[#Toc489521088|OData Protocol]][[#Toc489521088|9]]</div>

<div style="margin-left:0.1in;margin-right:0in;">[[#Toc489521089|Consuming OData2SPARQL]][[#Toc489521089|10]]</div>

<div style="margin-left:0.2in;margin-right:0in;">[[#Toc489521090|Development Tools]][[#Toc489521090|10]]</div>

<div style="margin-left:0.3in;margin-right:0in;">[[#Toc489521091|XOData]][[#Toc489521091|10]]</div>

<div style="margin-left:0.3in;margin-right:0in;">[[#Toc489521092|LINQPad]][[#Toc489521092|11]]</div>

<div style="margin-left:0.2in;margin-right:0in;">[[#Toc489521093|Browsing Data]][[#Toc489521093|13]]</div>

<div style="margin-left:0.3in;margin-right:0in;">[[#Toc489521094|Lens2OData]][[#Toc489521094|13]]</div>

<div style="margin-left:0.3in;margin-right:0in;">[[#Toc489521095|Excel/PowerQuery]][[#Toc489521095|14]]</div>

<div style="margin-left:0.2in;margin-right:0in;">[[#Toc489521096|Application Development Frameworks]][[#Toc489521096|17]]</div>

<div style="margin-left:0.3in;margin-right:0in;">[[#Toc489521097|OpenUI5]][[#Toc489521097|18]]</div>

<div style="margin-left:0.3in;margin-right:0in;">[[#Toc489521098|webIDE]][[#Toc489521098|18]]</div>

<div style="color:#575f6d;">[[#Toc489521099|What does OData2SPARQL do?]][[#Toc489521099|21]]</div>

<div style="margin-left:0.1in;margin-right:0in;">[[#Toc489521100|OData2SPARQL URI Query]][[#Toc489521100|21]]</div>

<div style="margin-left:0.1in;margin-right:0in;">[[#Toc489521101|Mapping RDF to OData Models]][[#Toc489521101|21]]</div>

<div style="margin-left:0.2in;margin-right:0in;">[[#Toc489521102|Schema]][[#Toc489521102|22]]</div>

<div style="margin-left:0.2in;margin-right:0in;">[[#Toc489521103|EntityType]][[#Toc489521103|22]]</div>

<div style="margin-left:0.3in;margin-right:0in;">[[#Toc489521104|Key]][[#Toc489521104|23]]</div>

<div style="margin-left:0.2in;margin-right:0in;">[[#Toc489521105|Property]][[#Toc489521105|23]]</div>

<div style="margin-left:0.3in;margin-right:0in;">[[#Toc489521106|Simple Property]][[#Toc489521106|24]]</div>

<div style="margin-left:0.3in;margin-right:0in;">[[#Toc489521107|Complex Property]][[#Toc489521107|24]]</div>

<div style="margin-left:0.3in;margin-right:0in;">[[#Toc489521108|Collection Property]][[#Toc489521108|24]]</div>

<div style="margin-left:0.2in;margin-right:0in;">[[#Toc489521109|Navigation Property and Association]][[#Toc489521109|24]]</div>

<div style="margin-left:0.2in;margin-right:0in;">[[#Toc489521110|Incoming Navigation Property and Association]][[#Toc489521110|25]]</div>

<div style="margin-left:0.2in;margin-right:0in;">[[#Toc489521111|EntityContainer]][[#Toc489521111|26]]</div>

<div style="margin-left:0.3in;margin-right:0in;">[[#Toc489521112|EntitySets]][[#Toc489521112|26]]</div>

<div style="margin-left:0.3in;margin-right:0in;">[[#Toc489521113|AssociationSets]][[#Toc489521113|26]]</div>

<div style="margin-left:0.1in;margin-right:0in;">[[#Toc489521114|OData to SPARQL Query Mapping]][[#Toc489521114|27]]</div>

<div style="margin-left:0.2in;margin-right:0in;">[[#Toc489521115|ResourcePath mapping to SPARQL]][[#Toc489521115|28]]</div>

<div style="margin-left:0.3in;margin-right:0in;">[[#Toc489521116|EntitySet resourcePath]][[#Toc489521116|28]]</div>

<div style="margin-left:0.3in;margin-right:0in;">[[#Toc489521117|Entity resourcePath]][[#Toc489521117|29]]</div>

<div style="margin-left:0.3in;margin-right:0in;">[[#Toc489521118|Entity/NavigationProperty resourcePath]][[#Toc489521118|29]]</div>

<div style="margin-left:0.2in;margin-right:0in;">[[#Toc489521119|QueryOptions mapping to SPARQL]][[#Toc489521119|29]]</div>

<div style="margin-left:0.3in;margin-right:0in;">[[#Toc489521120|TOP and SKIP mapping to SPARQL]][[#Toc489521120|29]]</div>

<div style="margin-left:0.3in;margin-right:0in;">[[#Toc489521121|Expand mapping to SPARQL]][[#Toc489521121|30]]</div>

<div style="margin-left:0.3in;margin-right:0in;">[[#Toc489521122|Select mapping to SPARQL]][[#Toc489521122|30]]</div>

<div style="margin-left:0.3in;margin-right:0in;">[[#Toc489521123|FILTER mapping to SPARQL]][[#Toc489521123|31]]</div>

<div style="margin-left:0.2in;margin-right:0in;">[[#Toc489521124|Constructing the Results]][[#Toc489521124|32]]</div>

<div style="margin-left:0.2in;margin-right:0in;">[[#Toc489521125|Anatomy of Generated Queries]][[#Toc489521125|33]]</div>

<div style="margin-left:0.1in;margin-right:0in;">[[#Toc489521126|OData4SPARQL Vocabulary]][[#Toc489521126|33]]</div>

<div style="margin-left:0.2in;margin-right:0in;">[[#Toc489521127|Classes]][[#Toc489521127|33]]</div>

<div style="margin-left:0.3in;margin-right:0in;">[[#Toc489521128|OData4SPARQL:Dataset]][[#Toc489521128|33]]</div>

<div style="margin-left:0.3in;margin-right:0in;">[[#Toc489521129|OData4SPARQL:Metadata]][[#Toc489521129|33]]</div>

<div style="margin-left:0.3in;margin-right:0in;">[[#Toc489521130|OData4SPARQL:Operation]][[#Toc489521130|34]]</div>

<div style="margin-left:0.3in;margin-right:0in;">[[#Toc489521131|OData4SPARQL:Prefix]][[#Toc489521131|34]]</div>

<div style="margin-left:0.3in;margin-right:0in;">[[#Toc489521132|OData4SPARQL:Profile]][[#Toc489521132|35]]</div>

<div style="margin-left:0.2in;margin-right:0in;">[[#Toc489521133|Properties]][[#Toc489521133|35]]</div>

<div style="margin-left:0.3in;margin-right:0in;">[[#Toc489521134|OData4sparql:dataRepository]][[#Toc489521134|35]]</div>

<div style="margin-left:0.3in;margin-right:0in;">[[#Toc489521135|OData]][[#Toc489521135|4sparql:datasetPrefix]][[#Toc489521135|35]]</div>

<div style="margin-left:0.3in;margin-right:0in;">[[#Toc489521136|OData]][[#Toc489521136|4sparql:defaultPrefix]][[#Toc489521136|35]]</div>

<div style="margin-left:0.3in;margin-right:0in;">[[#Toc489521137|OData]][[#Toc489521137|4sparql:defaultQueryLimit]][[#Toc489521137|36]]</div>

<div style="margin-left:0.3in;margin-right:0in;">[[#Toc489521138|OData]][[#Toc489521138|4sparql:namespace]][[#Toc489521138|36]]</div>

<div style="margin-left:0.3in;margin-right:0in;">[[#Toc489521139|OData]][[#Toc489521139|4sparql:prefix]][[#Toc489521139|36]]</div>

<div style="margin-left:0.3in;margin-right:0in;">[[#Toc489521140|OData]][[#Toc489521140|4sparql:sparqlProfile]][[#Toc489521140|36]]</div>

<div style="margin-left:0.3in;margin-right:0in;">[[#Toc489521141|OData]][[#Toc489521141|4sparql:vocabularyRepository]][[#Toc489521141|37]]</div>

<div style="margin-left:0.3in;margin-right:0in;">[[#Toc489521142|OData]][[#Toc489521142|4sparql:vocabularyMetaModel]][[#Toc489521142|37]]</div>

<div style="margin-left:0.3in;margin-right:0in;">[[#Toc489521143|OData]][[#Toc489521143|4sparql:withRdfAnnotations]][[#Toc489521143|37]]</div>

<div style="margin-left:0.3in;margin-right:0in;">[[#Toc489521144|OData]][[#Toc489521144|4sparql:withSAPAnnotations]][[#Toc489521144|37]]</div>

<div style="margin-left:0.3in;margin-right:0in;">[[#Toc489521145|OData]][[#Toc489521145|4sparql:UseBaseType]][[#Toc489521145|38]]</div>

<div style="margin-left:0.3in;margin-right:0in;">[[#Toc489521146|odata4sparql:deleteBody]][[#Toc489521146|39]]</div>

<div style="margin-left:0.3in;margin-right:0in;">[[#Toc489521147|odata4sparql:insertBody]][[#Toc489521147|39]]</div>

<div style="margin-left:0.3in;margin-right:0in;">[[#Toc489521148|odata4sparql:updateBody]][[#Toc489521148|39]]</div>

<div style="margin-left:0.3in;margin-right:0in;">[[#Toc489521149|odata4sparql:updatePropertyBody]][[#Toc489521149|39]]</div>

<div style="color:#575f6d;">[[#Toc489521150|How to Use OData2SPARQL]][[#Toc489521150|40]]</div>

<div style="margin-left:0.1in;margin-right:0in;">[[#Toc489521151|Installing the OData2SPARQL service]][[#Toc489521151|40]]</div>

<div style="margin-left:0.1in;margin-right:0in;">[[#Toc489521152|Service Configuration]][[#Toc489521152|40]]</div>

<div style="margin-left:0.1in;margin-right:0in;">[[#Toc489521153|Configuration File Locations]][[#Toc489521153|41]]</div>

<div style="margin-left:0.2in;margin-right:0in;">[[#Toc489521154|<catalina>\odata2sparql.v2\WEB-INF\classes\]][[#Toc489521154|41]]</div>

<div style="margin-left:0.2in;margin-right:0in;">[[#Toc489521155|<catalina>\odata2sparql.v2\WEB-INF\classes\ontologies\]][[#Toc489521155|41]]</div>

<div style="margin-left:0.2in;margin-right:0in;">[[#Toc489521156|<useradata>\inova8\odata2sparql\]][[#Toc489521156|41]]</div>

<div style="margin-left:0.2in;margin-right:0in;">[[#Toc489521157|<useradata>\inova8\odata2sparql\Repositories\]][[#Toc489521157|41]]</div>

<div style="margin-left:0.1in;margin-right:0in;">[[#Toc489521158|Models Configuration]][[#Toc489521158|42]]</div>

<div style="margin-left:0.2in;margin-right:0in;">[[#Toc489521159|Models Configuration File]][[#Toc489521159|42]]</div>

<div style="margin-left:0.2in;margin-right:0in;">[[#Toc489521160|Data and Vocabulary Repositories]][[#Toc489521160|42]]</div>

<div style="margin-left:0.3in;margin-right:0in;">[[#Toc489521161|OData Service Declaration]][[#Toc489521161|42]]</div>

<div style="margin-left:0.3in;margin-right:0in;">[[#Toc489521162|dataRepository Declaration]][[#Toc489521162|43]]</div>

<div style="margin-left:0.3in;margin-right:0in;">[[#Toc489521163|vocabularyRepository Declaration]][[#Toc489521163|43]]</div>

<div style="margin-left:0.3in;margin-right:0in;">[[#Toc489521164|Endpoint declarations]][[#Toc489521164|44]]</div>

<div style="margin-left:0.3in;margin-right:0in;">[[#Toc489521165|Complete Template for New Service]][[#Toc489521165|44]]</div>

<div style="margin-left:0.2in;margin-right:0in;">[[#Toc489521166|Model Specification Validation]][[#Toc489521166|46]]</div>

<div style="margin-left:0.1in;margin-right:0in;">[[#Toc489521167|Operations Configuration]][[#Toc489521167|46]]</div>

<div style="margin-left:0.2in;margin-right:0in;">[[#Toc489521168|Operation Catalog]][[#Toc489521168|47]]</div>

<div style="margin-left:0.2in;margin-right:0in;">[[#Toc489521169|Operation Configuration Example]][[#Toc489521169|47]]</div>

<div style="margin-left:0.2in;margin-right:0in;">[[#Toc489521170|Parameterized Operation Configuration Example]][[#Toc489521170|51]]</div>

<div style="margin-left:0.2in;margin-right:0in;">[[#Toc489521171|Adding CRUD support to Operations]][[#Toc489521171|54]]</div>

<div style="margin-left:0.2in;margin-right:0in;">[[#Toc489521172|OData4sparql.Operation Example]][[#Toc489521172|55]]</div>

<div style="margin-left:0.2in;margin-right:0in;">[[#Toc489521173|Operation Specification Validation]][[#Toc489521173|56]]</div>

<div style="margin-left:0.1in;margin-right:0in;">[[#Toc489521174|Managing the Service]][[#Toc489521174|56]]</div>

<div style="margin-left:0.2in;margin-right:0in;">[[#Toc489521175|$RESET and $RELOAD]][[#Toc489521175|56]]</div>

<div style="margin-left:0.2in;margin-right:0in;">[[#Toc489521176|Logging]][[#Toc489521176|57]]</div>

<div style="color:#575f6d;">[[#Toc489521177|Known Issues]][[#Toc489521177|58]]</div>

<div style="margin-left:0.1in;margin-right:0in;">[[#Toc489521178|RDF to OData Metadata-mapping Issues]][[#Toc489521178|58]]</div>

<div style="margin-left:0.2in;margin-right:0in;">[[#Toc489521179|Properties with multiple domains]][[#Toc489521179|58]]</div>

<div style="margin-left:0.2in;margin-right:0in;">[[#Toc489521180|Classes with multiple super-classes]][[#Toc489521180|58]]</div>

<div style="margin-left:0.2in;margin-right:0in;">[[#Toc489521181|Incomplete Reasoning leading to incomplete results]][[#Toc489521181|58]]</div>

<div style="margin-left:0.1in;margin-right:0in;">[[#Toc489521182|Usage within Application Issues]][[#Toc489521182|59]]</div>

<div style="margin-left:0.2in;margin-right:0in;">[[#Toc489521183|Spotfire]][[#Toc489521183|59]]</div>

<div style="margin-left:0.3in;margin-right:0in;">[[#Toc489521184|Spotfire OData query ‘builder’ does not support navigation property navigation]][[#Toc489521184|59]]</div>

<div style="margin-left:0.2in;margin-right:0in;">[[#Toc489521185|SAP WebIDE]][[#Toc489521185|59]]</div>

<div style="margin-left:0.3in;margin-right:0in;">[[#Toc489521186|OData2SPARQL does not support an entity request within a batch]][[#Toc489521186|59]]</div>

<div style="margin-left:0.3in;margin-right:0in;">[[#Toc489521187|SAPUI5 does not fully support classes derived from a BaseType]][[#Toc489521187|60]]</div>

<div style="color:#575f6d;">[[#Toc489521188|Glossary]][[#Toc489521188|62]]</div>

<div style="color:#575f6d;">[[#Toc489521189|Bibliography]][[#Toc489521189|63]]</div>

<div style="color:#575f6d;">[[#Toc489521190|Appendix]][[#Toc489521190|64]]</div>

<div style="margin-left:0.1in;margin-right:0in;">[[#Toc489521191|OData4SPARQL:Metadata Queries]][[#Toc489521191|64]]</div>

<div style="margin-left:0.2in;margin-right:0in;">[[#Toc489521192|OData Models Queries]][[#Toc489521192|64]]</div>

<div style="margin-left:0.3in;margin-right:0in;">[[#Toc489521193|http://inova8.com/OData4sparql#prefixQuery]][[#Toc489521193|64]]</div>

<div style="margin-left:0.3in;margin-right:0in;">[[#Toc489521194|http://inova8.com/OData4sparql#repositoryQuery]][[#Toc489521194|64]]</div>

<div style="margin-left:0.3in;margin-right:0in;">[[#Toc489521195|http://inova8.com/OData4sparql#datasetQuery (deprecated)]][[#Toc489521195|65]]</div>

<div style="margin-left:0.2in;margin-right:0in;">[[#Toc489521196|OData $metadata Inference Queries]][[#Toc489521196|65]]</div>

<div style="margin-left:0.3in;margin-right:0in;">[[#Toc489521197|http://inova8.com/OData4sparql#associationQuery]][[#Toc489521197|65]]</div>

<div style="margin-left:0.3in;margin-right:0in;">[[#Toc489521198|http://inova8.com/OData4sparql#classQuery]][[#Toc489521198|65]]</div>

<div style="margin-left:0.3in;margin-right:0in;">[[#Toc489521199|http://inova8.com/OData4sparql#datatypeQuery (deprecated)]][[#Toc489521199|66]]</div>

<div style="margin-left:0.3in;margin-right:0in;">[[#Toc489521200|http://inova8.com/OData4sparql#graphQuery]][[#Toc489521200|66]]</div>

<div style="margin-left:0.3in;margin-right:0in;">[[#Toc489521201|http://inova8.com/OData4sparql#inverseAssociationQuery]][[#Toc489521201|66]]</div>

<div style="margin-left:0.3in;margin-right:0in;">[[#Toc489521202|http://inova8.com/OData4sparql#operationArgumentQuery]][[#Toc489521202|66]]</div>

<div style="margin-left:0.3in;margin-right:0in;">[[#Toc489521203|http://inova8.com/OData4sparql#operationAssociationResultQuery]][[#Toc489521203|66]]</div>

<div style="margin-left:0.3in;margin-right:0in;">[[#Toc489521204|http://inova8.com/OData4sparql#operationPropertyResultQuery]][[#Toc489521204|67]]</div>

<div style="margin-left:0.3in;margin-right:0in;">[[#Toc489521205|http://inova8.com/OData4sparql#operationQuery]][[#Toc489521205|67]]</div>

<div style="margin-left:0.3in;margin-right:0in;">[[#Toc489521206|http://inova8.com/OData4sparql#propertyQuery]][[#Toc489521206|67]]</div>

<div style="margin-left:0.1in;margin-right:0in;">[[#Toc489521207|Example OData to SPARQL Mapping]][[#Toc489521207|68]]</div>

<div style="margin-left:0.2in;margin-right:0in;">[[#Toc489521208|Example: filtering and limited property selection]][[#Toc489521208|68]]</div>

<div style="margin-left:0.2in;margin-right:0in;">[[#Toc489521209|Example: aggregation]][[#Toc489521209|69]]</div>

<div style="margin-left:0.2in;margin-right:0in;">[[#Toc489521210|Example: query limited to particular instances]][[#Toc489521210|69]]</div>

<div style="margin-left:0.2in;margin-right:0in;">[[#Toc489521211|Example: Navigating through object-properties]][[#Toc489521211|70]]</div>

<div style="margin-left:0.2in;margin-right:0in;">[[#Toc489521212|Example: Expanding all object properties]][[#Toc489521212|71]]</div>

<div style="margin-left:0.2in;margin-right:0in;">[[#Toc489521213|Example: Expanding collections using Lambda ‘Any’]][[#Toc489521213|72]]</div>

<div style="margin-left:0.2in;margin-right:0in;">[[#Toc489521214|Example: Expanding collections using Lambda ‘All’]][[#Toc489521214|72]]</div>

<div style="margin-left:0.1in;margin-right:0in;">[[#Toc489521215|Example Queries]][[#Toc489521215|73]]</div>

<div style="margin-left:0.2in;margin-right:0in;">[[#Toc489521216|NW/Customer?$top=3]][[#Toc489521216|73]]</div>

<div style="margin-left:0.2in;margin-right:0in;">[[#Toc489521217|NW/Customer('NWD%3ACustomer-ALFKI')]][[#Toc489521217|73]]</div>

<div style="margin-left:0.1in;margin-right:0in;">[[#Toc489521218|Example Updatable Operations]][[#Toc489521218|75]]</div>

<div style="margin-left:0.2in;margin-right:0in;">[[#Toc489521219|Customer_Order]][[#Toc489521219|75]]</div>

<div style="margin-left:0.3in;margin-right:0in;">[[#Toc489521220|Operation Query]][[#Toc489521220|75]]</div>

<div style="margin-left:0.3in;margin-right:0in;">[[#Toc489521221|Operation DELETE]][[#Toc489521221|75]]</div>

<div style="margin-left:0.3in;margin-right:0in;">[[#Toc489521222|Operation INSERT]][[#Toc489521222|76]]</div>

<div style="margin-left:0.3in;margin-right:0in;">[[#Toc489521223|Operation UPDATE]][[#Toc489521223|76]]</div>

<div style="margin-left:0.3in;margin-right:0in;">[[#Toc489521224|Operation UPDATE PROPERTY]][[#Toc489521224|77]]</div>


<div style="color:#e65b01;"></div>

'''Figures'''[[#Toc489521225|Figure 1: OData4SPARQL proxy between Semantic information and Application Development]][[#Toc489521225|10]]

[../../../../../C:%5CUsers%5CPeter%5CGoogle%20Drive%5COdata2Sparql%5COData2SPARQL.v4.docx#_Toc489521226 Figure 2: Browsing the EDM model Published by OPDaTa4SPARQL using XOData][../../../../../C:%5CUsers%5CPeter%5CGoogle%20Drive%5COdata2Sparql%5COData2SPARQL.v4.docx#_Toc489521226 11]

[../../../../../C:%5CUsers%5CPeter%5CGoogle%20Drive%5COdata2Sparql%5COData2SPARQL.v4.docx#_Toc489521227 Figure 3: Querying The OData4SPARQL Endpoints Using XODATA][../../../../../C:%5CUsers%5CPeter%5CGoogle%20Drive%5COdata2Sparql%5COData2SPARQL.v4.docx#_Toc489521227 11]

[[#Toc489521228|Figure 4: Browsing and Querying the OData4SPARQL Endpoints Using LINQPad]][[#Toc489521228|12]]

[[#Toc489521229|Figure 5: Browsing DBPedia SPARQLEndpoint Using LINQPad via OData4SPARQL]][[#Toc489521229|13]]

[[#Toc489521230|Figure 6: lens2OData Navigation]][[#Toc489521230|14]]

[[#Toc489521231|Figure 7: Browsing the OData4SPARQL Endpoint model with PowerQuery]][[#Toc489521231|15]]

[../../../../../C:%5CUsers%5CPeter%5CGoogle%20Drive%5COdata2Sparql%5COData2SPARQL.v4.docx#_Toc489521232 Figure 8: Setting Up Initial Source of Data in PowerQuery][../../../../../C:%5CUsers%5CPeter%5CGoogle%20Drive%5COdata2Sparql%5COData2SPARQL.v4.docx#_Toc489521232 16]

[[#Toc489521233|Figure 9: Expanding Details in PowerQuery]][[#Toc489521233|16]]

[[#Toc489521234|Figure 10: Navigating through related data with PowerQuery]][[#Toc489521234|17]]

[../../../../../C:%5CUsers%5CPeter%5CGoogle%20Drive%5COdata2Sparql%5COData2SPARQL.v4.docx#_Toc489521235 Figure 11: Importing data from OData4SPARQL with PowerQuery][../../../../../C:%5CUsers%5CPeter%5CGoogle%20Drive%5COdata2Sparql%5COData2SPARQL.v4.docx#_Toc489521235 17]

[[#Toc489521236|Figure 12: OPENUI5 Application using OData2SPARQL endpoint]][[#Toc489521236|18]]

[[#Toc489521237|Figure 13: WEB IDE Data Connection definition]][[#Toc489521237|19]]

[[#Toc489521238|Figure 14: WEB IDE Template Customization]][[#Toc489521238|20]]

[[#Toc489521239|Figure 15: WEB IDE template Application Example]][[#Toc489521239|20]]

[../../../../../C:%5CUsers%5CPeter%5CGoogle%20Drive%5COdata2Sparql%5COData2SPARQL.v4.docx#_Toc489521240 Figure 16: OData URI Structure][../../../../../C:%5CUsers%5CPeter%5CGoogle%20Drive%5COdata2Sparql%5COData2SPARQL.v4.docx#_Toc489521240 21]

[[#Toc489521241|Figure 17: Validation problems View]][[#Toc489521241|46]]

[[#Toc489521242|Figure 18: OData Operation as pseudo Semantic Class]][[#Toc489521242|46]]

[[#Toc489521243|Figure 19: Pseudo-Class with Additional Predicates and Inverses]][[#Toc489521243|48]]

[[#Toc489521244|Figure 20: Buiding an OData Operation sp:Select]][[#Toc489521244|50]]

[[#Toc489521245|Figure 21: Adding Paramter Constraint to Operation]][[#Toc489521245|53]]

[[#Toc489521246|Figure 22: Validation problems View]][[#Toc489521246|56]]

'''Tables'''[[#Toc489521247|Table 1: OData and SPARQL/RDF: Contradictory or Complementary?]][[#Toc489521247|8]]

[[#Toc489521248|Table 2: OData as a complement to RDF/SPARQL]][[#Toc489521248|8]]

[[#Toc489521249|Table 3: Contradictions between OData and RDF/SPARQL]][[#Toc489521249|9]]

[[#Toc489521250|Table 4: OData/EDM and RDF Mapping]][[#Toc489521250|22]]

<div style="color:#575f6d;"></div>

= {{anchor|Toc489521085}} Why OData2SPARQL? =

To compare SPARQL with OData is somewhat misleading. After all SPARQL has its roots as a very powerful query language for RDF data, and is not intended as a RESTful protocol. Similarly OData has its roots as an abstract interface to any type of datastore, not as a specification of that datastore. Some have said “OData is the equivalent of ODBC for the Web”.


The data management strengths of SPARQL/RDF can be combined with the application development strengths of OData with a protocol proxy: OData2SPARQL, a Janus-point between the application development world and the semantic information world.

== {{anchor|Toc489521086}} OData and SPARQL/RDF: Contradictory or Complimentary? ==

We all know that information is an essential ingredient to successful execution of most jobs today. In that sense we are all information-workers. However delivering information in a suitable form such that workers can take action, and hence produce results, still presents significant difficulties to the enterprise information worker:


* Only corporate information can be accessed.
* Cannot join the dots between internal and external data.
* Ad-hoc queries across structured data often restricted to predefined reports (and hence predefined questions)






{| style="border-spacing:0;width:6.9931in;"
|- style="border:0.5pt solid #000000;padding-top:0in;padding-bottom:0in;padding-left:0.0785in;padding-right:0.075in;"
| colspan="3"  align=center| '''OData and SPARQL/RDF: Contradictory or Complimentary?'''
|- style="border:0.5pt solid #000000;padding-top:0in;padding-bottom:0in;padding-left:0.0785in;padding-right:0.075in;"
|| 
|| '''OData'''
|| '''SPARQL/RDF'''
|- style="border:0.5pt solid #000000;padding-top:0in;padding-bottom:0in;padding-left:0.0785in;padding-right:0.075in;"
|| '''Strengths'''
|| * <div style="margin-left:0.1409in;margin-right:0in;">Schema discovery</div>
* <div style="margin-left:0.1409in;margin-right:0in;">OData provides a data source neutral web service interface which means application components can be developed independently of the back end datasource. </div>
* <div style="margin-left:0.1409in;margin-right:0in;">Supports CRUD</div>
* <div style="margin-left:0.1409in;margin-right:0in;">Not limited to any particular physical data storage</div>
* <div style="margin-left:0.1409in;margin-right:0in;">Client tooling support</div>
* <div style="margin-left:0.1409in;margin-right:0in;">Easy to use from JavaScript</div>
* <div style="margin-left:0.1409in;margin-right:0in;">Growing set of OData productivity tools such as Excel, SharePoint, Tableau and BusinessObjects.</div>
* <div style="margin-left:0.1409in;margin-right:0in;">Growing set of OData frameworks such as SAPUI5, OpenUI5, and SAP WebIDE</div>
* <div style="margin-left:0.1409in;margin-right:0in;">Growing set of independent development tools such as LINQPad, and XOData</div>
* <div style="margin-left:0.1409in;margin-right:0in;">Based on open (OASIS) standards after being initiated by Microsoft</div>
* <div style="margin-left:0.1409in;margin-right:0in;">Strong commercial support from Microsoft, IBM, and SAP.</div>
* <div style="margin-left:0.1409in;margin-right:0in;">OData is not limited to traditional RDBMS applications. Vendors of real-time data such as OSI are publishing their data as an OData endpoint.</div>




|| * <div style="margin-left:0.1535in;margin-right:0in;">Extremely flexible schema that can change over time.</div>
* <div style="margin-left:0.1535in;margin-right:0in;">Vendor independent.</div>
* <div style="margin-left:0.1535in;margin-right:0in;">Portability of data between triple stores.</div>
* <div style="margin-left:0.1535in;margin-right:0in;">Federation over multiple, disparate, data-sources is inherent in the intent of RDF/SPARQL.</div>
* <div style="margin-left:0.1535in;margin-right:0in;">Increasingly standard format for publishing open data.</div>
* <div style="margin-left:0.1535in;margin-right:0in;">Linked Open Data expanding.</div>
* <div style="margin-left:0.1535in;margin-right:0in;">Identities globally defined.</div>
* <div style="margin-left:0.1535in;margin-right:0in;">Inferencing allows deduction of additional facts not originally asserted which can be queried via SPARQL.</div>
* <div style="margin-left:0.1535in;margin-right:0in;">Based on open (W3C) standards</div>


|- style="border:0.5pt solid #000000;padding-top:0in;padding-bottom:0in;padding-left:0.0785in;padding-right:0.075in;"
|| '''Weaknesses'''
|| * <div style="margin-left:0.1409in;margin-right:0in;">Was perceived as vendor (Microsoft) protocol</div>
* <div style="margin-left:0.1409in;margin-right:0in;">Built around the use of a static data-model (RDBMS, JPA, etc)</div>
* <div style="margin-left:0.1409in;margin-right:0in;">No concept of federation of data-sources</div>
* <div style="margin-left:0.1409in;margin-right:0in;">Identities defined with respect to the server.</div>
* <div style="margin-left:0.1409in;margin-right:0in;">Inferencing limited to sub-classes of objects</div>




|| * <div style="margin-left:0.1535in;margin-right:0in;">Application development frameworks that are aligned with RDF/SPARQL limited. </div>
* <div style="margin-left:0.1535in;margin-right:0in;">Difficult to access from de-facto standard BI tools such as Excel.</div>
* <div style="margin-left:0.1535in;margin-right:0in;">Difficult to report using popular reporting tools </div>




|-
|}
<div style="text-align:center;">{{anchor|Toc489521247}} '''Table 1: OData and SPARQL/RDF: Contradictory or Complementary?'''</div>* Although JSON-LD , a method of transporting&nbsp;[http://en.wikipedia.org/wiki/Linked_Data Linked Data]&nbsp;using&nbsp;[http://en.wikipedia.org/wiki/JSON JSON], it focusses on the transportation of linked data (RDF) as JSON rather than defining the protocol for a RESTful CRUD interface.



== {{anchor|Toc489521087}} Benefits of OData2SPARQL proxy server ==




{| style="border-spacing:0;width:6.9965in;"
|- style="border:0.5pt solid #000000;padding-top:0in;padding-bottom:0in;padding-left:0.0785in;padding-right:0.075in;"
| colspan="2" | OData as a complement to RDF/SPARQL
|- style="border:0.5pt solid #000000;padding-top:0in;padding-bottom:0in;padding-left:0.0785in;padding-right:0.075in;"
|| '''Complementary'''
|| * <div style="margin-left:0.2374in;margin-right:0in;">Brings together the strength of a ubiquitous RESTful interface standard (OData) with the flexibility, federation ability of RDF/SPARQL.</div>
* <div style="margin-left:0.2374in;margin-right:0in;">Allows standard queries to be published via the OData service along with the deduced classes</div>
* <div style="margin-left:0.2374in;margin-right:0in;">SPARQL/OData Interop proposed W3C interoperation proxy between OData and SPARQL </div>
* <div style="margin-left:0.2374in;margin-right:0in;">Opens up many popular user-interface development frameworks and tools such as KendUI and SAP WebIDE.</div>
* <div style="margin-left:0.2374in;margin-right:0in;">Acts as a Janus-point between application development and data-sources.</div>
* <div style="margin-left:0.2374in;margin-right:0in;">User interface developers are not, and do not want to be, database developers. Therefore they want to use a standardized interface that abstracts away the database, even to the extent of what type of database: RDBMS, NoSQL, or RDF/SPARQL </div>
* <div style="margin-left:0.2374in;margin-right:0in;">By providing an OData4SPARQL server, it opens up any SPARQL data-source to the C#/LINQ development world.</div>
* <div style="margin-left:0.2374in;margin-right:0in;">Opens up many productivity tools such as Excel/PowerQuery, and SharePoint to be consumers of SPARQL data such as Dbpedia, Chembl, Chebi, BioPax and any of the Linked Open Data endpoints!</div>
* <div style="margin-left:0.2374in;margin-right:0in;">Microsoft has been joined by IBM and SAP using OData as their primary interface method which means there will many application developers familiar with OData as the means to communicate with a backend data source.</div>




|-
|}
<div style="text-align:center;">{{anchor|Toc489521248}} '''Table 2: OData as a complement to RDF/SPARQL'''</div>



{| style="border-spacing:0;width:6.9931in;"
|- style="border:0.5pt solid #000000;padding-top:0in;padding-bottom:0in;padding-left:0.0785in;padding-right:0.075in;"
| colspan="4"  align=center| '''Contradictions between OData and RDF/SPARQL'''
|- style="border:0.5pt solid #000000;padding-top:0in;padding-bottom:0in;padding-left:0.0785in;padding-right:0.075in;"
|| 
|| '''Issue'''
|| '''Description'''
|| '''Mitigation'''
|- style="border:0.5pt solid #000000;padding-top:0in;padding-bottom:0in;padding-left:0.0785in;padding-right:0.075in;"
|| '''Contradictions'''
|| OData 3NF versus RDF 1NF
|| RDF inherently supports multiple values for a property, whereas OData up to V2 only supported scalar values 
|| OData V3 supports collections of property values, which are supported by OData4SPARQL proxy server 
|- style="border:0.5pt solid #000000;padding-top:0in;padding-bottom:0in;padding-left:0.0785in;padding-right:0.075in;"
|| 
|| RDF Language tagging
|| RDF supports language tagging of strings
|| OData supports complex types, which are used to map a language tagged string to a complex type with separate language tag, and string value.
|- style="border:0.5pt solid #000000;padding-top:0in;padding-bottom:0in;padding-left:0.0785in;padding-right:0.075in;"
|| 
|| DatatypeProperties versus object-attributes
|| OWL DatatypeProperties are concepts independent of the class, bound to a class by a domain, range or OWL restriction. Conversely OData treats such properties bound to the class.
|| In OData4SPARQL The OWL DatatypeProperty is converted to an OData EntityType property for each of the DatatypeProperty domains.
|- style="border:0.5pt solid #000000;padding-top:0in;padding-bottom:0in;padding-left:0.0785in;padding-right:0.075in;"
|| 
|| Multiple inheritance
|| OData only supports single inheritance via the OData baseType declaration within an EntityType definition.
|| 
|- style="border:0.5pt solid #000000;padding-top:0in;padding-bottom:0in;padding-left:0.0785in;padding-right:0.075in;"
|| 
|| Multiple domain properties
|| An OWL ObjectProperty will be mapped to an OData Association. An Association can be between only one FromRole and one ToRole and the Association must be unique within the namespace.
|| OData Associations are created for each domain. The OData4SPARQL names these associations {Domain}_{ObjectProperty}, ensuring uniqueness.
|- style="border:0.5pt solid #000000;padding-top:0in;padding-bottom:0in;padding-left:0.0785in;padding-right:0.075in;"
|| 
|| Cardinality
|| The capabilities of OData V3 allow all DatatypeProperties to be OData collections. However the ontology might have further restrictions on the cardinality.
|| OData2SPARQL assumes cardinality will be managed by the backend triple store. However in future versions, if the cardinality is restricted to one or less, then the EntityType property can be declared as a scalar rather than a collection. 
|-
|}
<div style="text-align:center;">{{anchor|Toc489521249}} '''Table 3: Contradictions between OData and RDF/SPARQL'''</div>

== {{anchor|Toc489521088}} OData Protocol ==



What is the OData protocol? OData is a standardized protocol for creating and consuming data APIs. OData builds on core protocols like HTTP and commonly accepted methodologies like REST. The result is a uniform way to expose full-featured data APIs. &nbsp;Version 4.0 is being standardized at&nbsp;[http://en.wikipedia.org/wiki/OASIS_(organization) OASIS],&nbsp;and was released in March 2014. 


To compare SPARQL with OData is somewhat misleading. After all SPARQL has its roots as a very powerful query language for RDF data, and is not intended as a RESTful protocol. Similarly OData has its roots as an abstract interface to any type of datastore, not as a specification of that datastore. Some have said “OData is the equivalent of ODBC for the Web” .


The data management strengths of SPARQL/RDF can be combined with the application development strengths of OData with a protocol proxy: OData4SPARQL. OData4SPARQL is the Janus-point between the application development world and the semantic information world.


<div style="text-align:center;">[[Image:Picture 1187.png|top]]</div>

<div style="text-align:center;">{{anchor|Toc489521225}} '''Figure 1: OData4SPARQL proxy between Semantic information and Application Development'''</div>

== {{anchor|Toc489521089}} Consuming OData2SPARQL ==

=== {{anchor|Toc489521090}} Development Tools ===

==== {{anchor|Toc489521091}} XOData ====



A new online OData development is XOData from . Unlike other OData tools, XOData renders very useful relationship diagrams. The Northwind RDFD model published via OData4SPARQL endpoint is shown below:


<div style="text-align:center;">[[Image:.png|top]]</div>




XOData also allows the construct of queries as shown below:


<div style="text-align:center;">[[Image:.png|top]]</div>

<div style="text-align:center;"></div>

==== {{anchor|Toc489521092}} LINQPad ====



is a free development tool for interactively querying databases using C#/LINQ. Thus it supports Object, SQL, EntityFramework, WCF Data Services, and, most importantly for OData4SPARQWL, OData services. Since LINQPad is centered on the Microsoft frameworks, WCF, WPF etc, this illustrates how the use of OData can bridge between the Java worlds of many semantic tools, and the Microsoft worlds of corporate applications such as SharePoint and Excel.


LINQPad shows the contents of the EDM model as a tree. One can then select an entity within that tree, and then create a LINQ or Lambda query. The results of executing that query are then presented below in a grid. 

<div style="text-align:center;">[[Image:.png|top]]</div>

<div style="text-align:center;">{{anchor|Toc489521228}} '''Figure 4: Browsing and Querying the OData4SPARQL Endpoints Using LINQPad'''</div>


LINQPad and XOData are good for testing out queries against any datasource. Therefore this also demonstrates using the DBpedia SPARQL endpoint as shown below:


<div style="text-align:center;">[[Image:.png|top]]</div>

<div style="text-align:center;">{{anchor|Toc489521229}} '''Figure 5: Browsing DBPedia SPARQLEndpoint Using LINQPad via OData4SPARQL'''</div>

=== {{anchor|Toc489521093}} Browsing Data ===

One of the primary motivations for the creation of OData4SPARQL is to allow access to Linked Open Data and other SPARQLEndpoints from the ubiquitous enterprise and desktop tools such as SharePoint and Excel.

==== {{anchor|Toc489521094}} Lens2OData ====



The objectives of lens2OData are to provide a simple method of OData query construction driven by the metadata provide by OData services


* Provides metamodel-driven OData query construction
** Eliminates any configuration required to expose any OData service to lens2OData
* Allows searches to be saved and rerun
** Allows ease of use by casual users
* Allows queries to be pinned to ‘Lens’ dashboard panels
** Provides simple-to-use dashboard
* Searches can be parameterized
** Allows for easy configuration of queries
* Compatible with OData2sparql, a service that exposes any triple store as an OData service





[[Image:Picture 34.png|top]]

<div style="text-align:center;">{{anchor|Toc457486709}} {{anchor|Toc489521230}} '''Figure 6: lens2OData Navigation'''</div>

==== {{anchor|Toc489521095}} Excel/PowerQuery ====



“Power Query is a free add-in for Excel 2010 and up that provide users an easy way to discover, combine and refine data all within the familiar Excel interface.” 


PowerQuery allows a user to build their personal data-mart from external data, such as that published by OData2SPARQL. The user can fetch data from the datasource, add filters to that data, navigate through that data to other entities, and so on with PowerQuery recording the steps taken along the way. Once the data-mart is created it can be used within Excel as a PivotTable or a simple list within a sheet. PowerQuery caches this data, but since the steps to create the data have been recorded, it can be refreshed automatically by allowing PowerQuery to follow the same processing steps. This feature resolves the issue of concurrency in which the data-sources are continuously being updated with new data yet one cannot afford to always query the source of the data. These features are illustrated below using the Northwind.rdf endpoint published via OData2SPARQL:


<div style="text-align:center;">[[Image:.png|top]]</div>

<div style="text-align:center;">{{anchor|Toc489521231}} '''Figure 7: Browsing the OData4SPARQL Endpoint model with PowerQuery'''</div>


Choosing an entity set allows one to start filtering and navigating through the data, as shown in the ‘Applied Steps’ frame on the right.


Note that the selected source is showing all values as ‘List’ since each value can have zero, one, or more values as is allowed for RDF DatatypeProperties.


<div style="text-align:center;">[[Image:.png|top]]</div>

<div style="text-align:center;"></div>


As we expand the data, such as the companyProperty, we see that the Applied Steps records the steps take so that they can be repeated.

<div style="text-align:center;">[[Image:.png|top]]</div>

<div style="text-align:center;">{{anchor|Toc489521233}} '''Figure 9: Expanding Details in PowerQuery'''</div>


The above example expanded a DatatypeProperty collection. Alternatively we may navigate through a navigation property such as Customer_orders, the orders that are related to the selected customer:

<div style="text-align:center;">[[Image:.png|top]]</div>

<div style="text-align:center;">{{anchor|Toc489521234}} '''Figure 10: Navigating through related data with PowerQuery'''</div>


Once complete the data is imported into Excel:

<div style="text-align:center;">[[Image:.png|top]]</div>



Unlike conventional importing of data into Excel, the personal data-mart that was created in the process of selecting the data is still available.

=== {{anchor|Toc489521096}} Application Development Frameworks ===



There are a great number of superb application development frameworks that allow one to create cross platform (desktop, web, iOS, and Android), rich (large selection of components such as grids, charts, forms etc) applications. Most of these are based on the MVC or MVVM model both of which require a systematic and complete (CRUD) access to the back-end data via a RESTful API. Now that OData has been adopted by OASIS, the number of companies offering explicit support for OData is increasing, ranging from Microsoft, IBM, and SAP to real-time database vendors such as OSI. Similarly there are a number of frameworks, one of which is SAPUI5 which has an open source version OpenUI5 .

==== {{anchor|Toc489521097}} OpenUI5 ====



OpenUI5 is an impressive framework which makes MVVC/MVVM application development easy via the Eclipse-based IDE. Given that OData4SPARQL publishes any SPARQLEndpoint as an OData endpoint, it means that this development environment is immediately available for a semantic application development. The following illustrates a master-detail example against the Northwind.rdf SPARQL endpoint via OData2SPARQL.


<div style="text-align:center;">[[Image:Picture 1.png|top]]</div>

<div style="text-align:center;">{{anchor|Toc489521236}} '''Figure 12: OPENUI5 Application using OData2SPARQL endpoint'''</div>


Yes we could have cheated and used the Northwind OData endpoint directly, but the QNames of the Customer ID and Order Number reveals that the origin of the data is really RDF. 


==== {{anchor|Toc489521098}} webIDE ====

SAP Web IDE is a powerful, extensible, web-based integrated development tool that simplifies end-to-end application development. Since it is built around using OData datasources as its provider, then webIDE can be used as a semantic application IDE.

WebIDE runs either as a cloud based service supplied free by SAP, or can be downloaded as an Eclipse ORION application. Since the development is probably against a local OData endpoint, then the latter is more convenient.

Instructions for installing the Web IDE Personal edition can be found here: [https://wiki.scn.sap.com/wiki/display/SWI/SAP+Web+IDE+Personal+Edition SAP Web IDE Personal Edition]

Once installed an OData service definition file (for example Northwind) can be added to the SAPWebIDE\config_master\service.destinations\destinations folder, as follows

<div style="margin-left:0.5in;margin-right:0in;">Description=Northwind</div>

<div style="margin-left:0.5in;margin-right:0in;">Type=HTTP</div>

<div style="margin-left:0.5in;margin-right:0in;">TrustAll=true</div>

<div style="margin-left:0.5in;margin-right:0in;">Authentication=NoAuthentication</div>

<div style="margin-left:0.5in;margin-right:0in;">Name=Northwind</div>

<div style="margin-left:0.5in;margin-right:0in;">ProxyType=Internet</div>

<div style="margin-left:0.5in;margin-right:0in;">URL=http://localhost:8080</div>

<div style="margin-left:0.5in;margin-right:0in;">WebIDEUsage=odata_gen</div>

<div style="margin-left:0.5in;margin-right:0in;">WebIDESystem=Northwind</div>

<div style="margin-left:0.5in;margin-right:0in;">WebIDEEnabled=true</div>


Since the web IDE does not support basetypes, it is recommended OData repository definitionhas useBaseType false and withSAPAnnotations true

An application can be built using a template, for example the CRUD Master-Detail Application. During that process the Data Connection needs to be setup: choose Service URL, select the data service (Northwind) and enter the path of the particular endpoint (/odata2sparql/2.0/NW/)

<div style="text-align:center;">[[Image:Picture 26.png|top]]</div>

<div style="text-align:center;">{{anchor|Toc489521237}} '''Figure 13: WEB IDE Data Connection definition'''</div>

Since the Web IDE and OpenUI5 is truly model driven, the IDE creates a master-detail given the entities that you define in the next screen:

<div style="text-align:center;">[[Image:Picture 27.png|top]]</div>

<div style="text-align:center;">{{anchor|Toc489521238}} '''Figure 14: WEB IDE Template Customization'''</div>


The application is now complete and can be launched from the IDE:

<div style="text-align:center;">[[Image:Picture 28.png|top]]</div>

<div style="text-align:center;">{{anchor|Toc489521239}} '''Figure 15: WEB IDE template Application Example'''</div>

= {{anchor|Toc489521099}} What does OData2SPARQL do? =



OData2SPARQL is a proxy server that provides OData V2 and V4 access to any triplestore that published a SPARQL interface. OData2SPARQL provides the following capabilities:


# A RESTful API conforming to the OData standard via which applications can access the underlying RDF datasets.
# A mapping of the OData metadata model to the underling vocabulary and vice versa
# A conversion of the incoming OData query into the corresponding SPARQL query, and the conversion of the SPARQL results back into the OData results, which can be in Atom/XML or JSON format.
# A vocabulary (OData4sparql) that allows the mapping between OData and RDF/RDFS/OWL to be described.



== {{anchor|Toc489521100}} OData2SPARQL URI Query ==



The general structure of the OData URI is shown in Figure 16: OData URI Structure


{{clear}}
[[Image:Picture 2.png|none]]

An example of OData2SPARQL is as follows:

<div style="text-align:center;">http://localhost:8080/OData2sparql/2.0/NW/Customer?$top=1</div>

where 

<div style="margin-left:3in;margin-right:0in;">ServiceRoot = OData.svc/{Version}/{EndPoint}</div>

<div style="margin-left:3.3752in;margin-right:0in;">where </div>

<div style="margin-left:3.3752in;margin-right:0in;">{Version} = 2.0</div>

<div style="margin-left:3.3752in;margin-right:0in;">{EndPoint}= logical name of one of the endpoints described within the VoID model of the attached SPARQL data-sources. For example Northwind, an RDF equivalent of the ‘classic’ Northwind sample database.</div>

<div style="margin-left:3in;margin-right:0in;">ResourcePath = Customer</div>

<div style="margin-left:3in;margin-right:0in;">and QueryOption = $top=1</div>

== {{anchor|Toc489521101}} Mapping RDF to OData Models ==



It is frequently cited that one of the benefits of the semantic modeling is that it is the only approach that is truly model driven. To the extent that both model and the equivalent of the data schema (aka ontology) are defined using RDF, then this is indeed true especially when comparing with a traditional RDBMS or a less traditional model such as MongoDB in which the schema is decidedly hard-coded into the database. 


However in part this is what OData is trying to alleviate. The Entity Data Model (EDM) is the description of the data model that is being exposed by the OData service. 


Thus the first step in exposing an RDF datasource as an OData endpoint is to generate the EDM from the RDF model. 





{| align="center" style="border-spacing:0;width:6.934in;"
|- style="border:0.5pt solid #000000;padding-top:0in;padding-bottom:0in;padding-left:0.0785in;padding-right:0.075in;"
|| '''Feature'''
|| '''OData'''
|| '''RDF/SPARQL'''
|- style="border:0.5pt solid #000000;padding-top:0in;padding-bottom:0in;padding-left:0.0785in;padding-right:0.075in;"
|| Classes
|| EntityType
|| Class
|- style="border:0.5pt solid #000000;padding-top:0in;padding-bottom:0in;padding-left:0.0785in;padding-right:0.075in;"
|| Attributes
|| OData allows an entitytype to any number of property
|| The equivalent to OData attributes are OWL’s DatatypeProperty
|- style="border:0.5pt solid #000000;padding-top:0in;padding-bottom:0in;padding-left:0.0785in;padding-right:0.075in;"
|| Relationships
|| Navigation property
|| ObjectProperty
|- style="border:0.5pt solid #000000;padding-top:0in;padding-bottom:0in;padding-left:0.0785in;padding-right:0.075in;"
|| Inheritance
|| Property inheritance supported via sub-class definitions, but only single inheritance
|| 
|- style="border:0.5pt solid #000000;padding-top:0in;padding-bottom:0in;padding-left:0.0785in;padding-right:0.075in;"
|| Multi-valued properties
|| Supports collection properties as of V3.0 and above.
|| Inherently supports multi-valued properties
|- style="border:0.5pt solid #000000;padding-top:0in;padding-bottom:0in;padding-left:0.0785in;padding-right:0.075in;"
|| Language encoded
|| Supported via complex-types, with fields for the value and language.
|| Inherently supports language-tagged literals.
|- style="border:0.5pt solid #000000;padding-top:0in;padding-bottom:0in;padding-left:0.0785in;padding-right:0.075in;"
|| Extended datatypes
|| 
|| 
|- style="border:0.5pt solid #000000;padding-top:0in;padding-bottom:0in;padding-left:0.0785in;padding-right:0.075in;"
|| Namespaces
|| EntityTypes within the EDM belong to a namespace
|| Classes 
|- style="border:0.5pt solid #000000;padding-top:0in;padding-bottom:0in;padding-left:0.0785in;padding-right:0.075in;"
|| Primary identifier
|| Uses URL:

http://inova8.com/OData/v2/northwind/Company(‘northwind:Company1’)
|| Uses URI:

<http://inova8.com/northwind#Company1>
|-
|}
<div style="text-align:center;">{{anchor|Toc489521250}} '''Table 4: OData/EDM and RDF Mapping'''</div>

=== {{anchor|Toc489521102}} Schema ===



Entity types, associations, entity sets, and association sets are all defined within a concept of schema, which are allocated a namespace in just the same way as RDF/OWL classes, datatype- and object- properties carry their namespace along with their definition.


<div style="margin-left:0.5in;margin-right:0in;">EDM</div>


<div style="margin-left:1in;margin-right:0in;"><Schema xmlns="http://schemas.microsoft.com/ado/2006/04/edm" Namespace="northwind"></div>


<div style="margin-left:0.5in;margin-right:0in;">RDF</div>


<div style="margin-left:1in;margin-right:0in;"><rdf:RDF</div>

<div style="margin-left:1in;margin-right:0in;">xmlns:rdf="http://www.w3.org/1999/02/22-rdf-syntax-ns#"</div>

<div style="margin-left:1in;margin-right:0in;">xmlns:northwind="http://inova8.com/northwind#"</div>

<div style="margin-left:1in;margin-right:0in;">xmlns:owl="http://www.w3.org/2002/07/owl#"</div>

<div style="margin-left:1in;margin-right:0in;">xmlns:xsd="http://www.w3.org/2001/XMLSchema#"</div>

<div style="margin-left:1in;margin-right:0in;">xmlns:rdfs="http://www.w3.org/2000/01/rdf-schema#"</div>

<div style="margin-left:1in;margin-right:0in;">xml:base="http://inova8.com/northwind"></div>

=== {{anchor|Toc489521103}} EntityType ===



EntityTypes, which are the equivalent of RDFS/OWL classes, are structures consisting of named and typed properties and with a key. For example Customer, Employee, Supplier etc. Thus they are aligned with RDFS or OWL classes. Similarly EDM EntityTypes may have a BaseType from which it is derived. This is equivalent to the RDFS concept of rdfs:subClassOf:


<div style="margin-left:0.5in;margin-right:0in;">EDM</div>


<div style="margin-left:1in;margin-right:0in;"><EntityType Name="Customer" Abstract="false" BaseType="owl.Thing"></div>


<div style="margin-left:0.5in;margin-right:0in;">RDF</div>


<div style="margin-left:1in;margin-right:0in;">northwind:Customer a owl:Class ;</div>

<div style="margin-left:1in;margin-right:0in;">rdfs:label "Customer"^^xsd:string ;</div>

<div style="margin-left:1in;margin-right:0in;">rdfs:subClassOf owl:Thing .</div>

==== {{anchor|Toc489521104}} Key ====



In OData EDM each entity needs a Key to be defined. Of course in RDF the URL: is the universal identifier. In the mapping from RDF to EDM, we have assumed that every class inherits ultimately from the class rdfs:Resource. 


<div style="margin-left:0.5in;margin-right:0in;">EDM</div>


<div style="margin-left:1in;margin-right:0in;">…</div>

<div style="margin-left:1in;margin-right:0in;"><EntityType Name="Resource" Abstract="false"></div>

<div style="margin-left:1.5in;margin-right:0in;"><Key></div>

<div style="margin-left:2in;margin-right:0in;"><PropertyRef Name="Id"/></div>

<div style="margin-left:1.5in;margin-right:0in;"></Key></div>

<div style="margin-left:1in;margin-right:0in;"><Property Name="Id" Type="Edm.String" Nullable="false"/></div>

<div style="margin-left:1in;margin-right:0in;">…</div>


Of course within RDF the concept of the key is inherent within any statement so it does not have to be declared.


Unlike RDF, OData/EDM does not specify how the key should be constructed. In OData2SPARQL we chose to use the URL as the key value, either the full URL or the QName. Thus a Customer entitytype instance can be referenced as:


<div style="margin-left:0.5in;margin-right:0in;">Customer('northwind:FAMIA')</div>

Or 

<div style="margin-left:0.5in;margin-right:0in;">Customer(' http://inova8.com/northwind#FAMIA')</div>


We could also reference them as:


<div style="margin-left:0.5in;margin-right:0in;">Thing('northwind:FAMIA')</div>

Or 

<div style="margin-left:0.5in;margin-right:0in;">Thing('http://inova8.com/northwind#FAMIA')</div>

=== {{anchor|Toc489521105}} Property ===



OData EDM distinguishes between properties and navigation properties, in much the same way as OWL distinguishes between owl:DatatypeProperty, the equivalent of a property, and owl:ObjectProperty, the equivalent of a NavigationProperty


<div style="margin-left:0.5in;margin-right:0in;">EDM</div>


<div style="margin-left:1in;margin-right:0in;"><EntityType Name="Customer" Abstract="false" BaseType="owl.Thing"></div>

<div style="margin-left:1.5in;margin-right:0in;"><Property Name="phone" Type="rdf.langString" Nullable="false"/></div>

<div style="margin-left:1.5in;margin-right:0in;">…</div>


<div style="margin-left:0.5in;margin-right:0in;">RDF</div>


<div style="margin-left:1in;margin-right:0in;">northwind:phone a owl:DatatypeProperty ;</div>

<div style="margin-left:1in;margin-right:0in;">rdfs:domain northwind:Customer , northwind:Supplier ;</div>

<div style="margin-left:2.5in;margin-right:0in;">rdfs:label "Phone"^^xsd:string</div>

==== {{anchor|Toc489521106}} Simple Property ====



Most literal values within RDF can be mapped to simple primitive datatype values, and hence are classified as OData/EDM simple properties. This is accomplished by aligning the RDF xsd:Datatypes with the Edm primitive datatypes such as Edm.Decimal, Edm.String etc.


Note that supports the specialization of primitive types using TypeDefinitions. This would then align with the user defined rdfs:Datatypes within RDF. OData2SPARQL currently supports up to V3.0

==== {{anchor|Toc489521107}} Complex Property ====



RDF is inherently built around simple literals. However within RDF, strings are frequently language tagged such as “San”@es. EDM/OData datatypes do not include such tagging, therefore a ‘rdf.langString’ complex type is defined within the Edm ‘rdf’ schema to allow the language tag, if supplied, to be accessible via OData:


<div style="margin-left:0.5in;margin-right:0in;">EDM</div>


<div style="margin-left:1in;margin-right:0in;"><ComplexType Name="langString"></div>

<div style="margin-left:1.5in;margin-right:0in;"><Property Name="lang" Type="Edm.String" Nullable="true"/></div>

<div style="margin-left:1.5in;margin-right:0in;"><Property Name="value" Type="Edm.String" Nullable="false"/></div>

<div style="margin-left:1in;margin-right:0in;"></ComplexType> </div>


Thus in RDF we might have a value “San”@es which becomes in OData:


<div style="margin-left:0.5in;margin-right:0in;">Customer('northwind:FAMIA').city.value = ‘San’</div>

<div style="margin-left:0.5in;margin-right:0in;">Customer('northwind:FAMIA').city.lang =’ es’</div>

==== {{anchor|Toc489521108}} Collection Property ====



Another distinctive feature of RDF is that any property can take on zero, one, or many values all of which are valid unless there is an OWL cardinality restriction. As of OData V3.0, property types can be declared as collections of simple or complex types. 


EDM

<div style="margin-left:1in;margin-right:0in;">…</div>

<div style="margin-left:1in;margin-right:0in;"><Property Name="phone" Type="Collection(rdf.langString)" Nullable="false"/></div>

<div style="margin-left:1.5in;margin-right:0in;">…</div>

Note that one implication of this is that even if the property has only one value it will be mapped to a collection of one value, rather than a scalar.


Additionally, as shown in the example, the collection may be of complex property values, in this case rdf.langStrings.

=== {{anchor|Toc489521109}} Navigation Property and Association ===

Just like OWL, OData distinguishes between a datatype property and an object property. OData refers to an owl:objectProperty as an edm.NavigationProperty, reflecting its origins in the entity-relationship model in which a foreign key in one table or entitytype is used to navigation to an associated entity in another association table. 


OData/EDM is really quite verbose when declaring a navigation property, nevertheless the same concept as an OWL objectproperty can be described as follows.


<div style="margin-left:0.5in;margin-right:0in;">Associated with the EntityType are zero, one or more NavigationProperties. Each NavigationProperty is given a unique name within the EntityType as well as the Relationship which describes the record linking the two (FromRole and ToRole) EntityTypes.</div>


<div style="margin-left:0.5in;margin-right:0in;">Additionally we need to declare the Association. Again this reveals the origin of EDM within the ER world: an Association can be thought of as a description of a relational table that contains the many-to-many foreign-key mappings. </div>


<div style="margin-left:0.5in;margin-right:0in;">Since the Association is independent of the EntityType, it requires a unique name within the namespace. Thus OData2SPARQL uses for the name {FromRoleEntityType}_{ObjectProperty} as both a descriptive and unique name.</div>


<div style="margin-left:0.5in;margin-right:0in;">EDM</div>


<div style="margin-left:1in;margin-right:0in;"><EntityType Name="Customer" Abstract="false" BaseType="owl.Thing"></div>

<div style="margin-left:1.5in;margin-right:0in;"><NavigationProperty Name="Customer_orders" Relationship="northwind.Customer_orders" FromRole="Customer" ToRole="Order"/></div>

<div style="margin-left:1.5in;margin-right:0in;">…</div>


<div style="margin-left:1in;margin-right:0in;"><span style="color:#000000;"><Association Name="Customer_orders"></span></div>

<div style="margin-left:1.5in;margin-right:0in;"><span style="color:#000000;"><End Multiplicity="0..1" Role="Customer" Type="northwind.Customer" /></span></div>

<div style="margin-left:1.5in;margin-right:0in;"><span style="color:#000000;"><End Multiplicity="*" Role="Order" Type="northwind.Order" /></span></div>

<div style="margin-left:1.5in;margin-right:0in;"><span style="color:#000000;"><ReferentialConstraint></span></div>

<div style="margin-left:2in;margin-right:0in;"><span style="color:#000000;"><Principal Role="Customer"></span></div>

<div style="margin-left:2.5in;margin-right:0in;"><span style="color:#000000;"><PropertyRef Name="Id" /></span></div>

<div style="margin-left:2in;margin-right:0in;"><span style="color:#000000;"></Principal></span></div>

<div style="margin-left:2in;margin-right:0in;"><span style="color:#000000;"><Dependent Role="Order"></span></div>

<div style="margin-left:2.5in;margin-right:0in;"><span style="color:#000000;"><PropertyRef Name="Id" /></span></div>

<div style="margin-left:2in;margin-right:0in;"><span style="color:#000000;"></Dependent></span></div>

<div style="margin-left:1.5in;margin-right:0in;"><span style="color:#000000;"></ReferentialConstraint></span></div>

<div style="margin-left:1in;margin-right:0in;"><span style="color:#000000;"></Association></span></div>


<div style="margin-left:0.5in;margin-right:0in;">RDF</div>


<div style="margin-left:1in;margin-right:0in;">northwind:orders a owl:ObjectProperty ;</div>

<div style="margin-left:1.5in;margin-right:0in;">rdfs:domain northwind:Customer ;</div>

<div style="margin-left:1.5in;margin-right:0in;">rdfs:range northwind:Order ;</div>

<div style="margin-left:1.5in;margin-right:0in;">rdfs:label "orders"^^xsd:string .</div>


=== {{anchor|Toc489521110}} Incoming Navigation Property and Association ===

Within RDF, when we have a statement like {northwind:FAMIA northwind:order northwind:order_10347} we recognize an EDM navigationproperty, northwind:order, from Customer to Order. However when navigating through instances we might have an Order and wish to discover which Customer made that Order. Unfortunately, if there is no inverse navigation property from an Order to the corresponding Custoemr, there will be no easy way to get there.


Therefore for each and every navigation from a FromRole to a ToRole, we want to construct the inverse NavigationProperty. So pursuing the above example, we need a Navigationproeprty on the ToRole, Order, that allows us to navigate back to the FromEntity, Customer. This would allow us to find the Customer who was responsible for this particular order.


<div style="margin-left:1in;margin-right:0in;"><EntityType Name="Order" Abstract="false" BaseType="owl.Thing"></div>

<div style="margin-left:1.5in;margin-right:0in;"><NavigationProperty Name="orders_Customer" Relationship="northwind.orders_Customer" FromRole="Order" ToRole="Customer"/></div>

<div style="margin-left:1.5in;margin-right:0in;">…</div>


<div style="margin-left:1in;margin-right:0in;"><span style="color:#000000;"><Association Name="</span>orders_Customer<span style="color:#000000;"> "></span></div>

<div style="margin-left:1.5in;margin-right:0in;"><span style="color:#000000;"><End Multiplicity="0..1" Role="Order" Type="northwind.Order" /></span></div>

<div style="margin-left:1.5in;margin-right:0in;"><span style="color:#000000;"><End Multiplicity="*" Role="Customer" Type="northwind.Customer" /></span></div>

<div style="margin-left:1.5in;margin-right:0in;"><span style="color:#000000;"><ReferentialConstraint></span></div>

<div style="margin-left:2in;margin-right:0in;"><span style="color:#000000;"><Principal Role="Order"></span></div>

<div style="margin-left:2.5in;margin-right:0in;"><span style="color:#000000;"><PropertyRef Name="Id" /></span></div>

<div style="margin-left:2in;margin-right:0in;"><span style="color:#000000;"></Principal></span></div>

<div style="margin-left:2in;margin-right:0in;"><span style="color:#000000;"><Dependent Role="Customer"></span></div>

<div style="margin-left:2.5in;margin-right:0in;"><span style="color:#000000;"><PropertyRef Name="Id" /></span></div>

<div style="margin-left:2in;margin-right:0in;"><span style="color:#000000;"></Dependent></span></div>

<div style="margin-left:1.5in;margin-right:0in;"><span style="color:#000000;"></ReferentialConstraint></span></div>

<div style="margin-left:1in;margin-right:0in;"><span style="color:#000000;"></Association></span></div>


=== {{anchor|Toc489521111}} EntityContainer ===



As well as defining the EntityTypes and Assocations, the EDM defines the different containers of these: EntitySets, and AssociationsSets. One could imagine a RDBMS with a several tables containing customers, perhaps NationalCustomer, and InternationalCustomers. These would be two containers of the EntityType Customer. 


In RDF we do not have to worry about such details, however we need to define these within the EDM as it is the EntitySets that are being queried via the OData RESTful interface. 

==== {{anchor|Toc489521112}} EntitySets ====



Within OData2SPARQL we construct one EntitySet for each EntityType, with the same name as the EntityType to which it is related.


<div style="margin-left:1in;margin-right:0in;"><span style="color:#000000;"><EntityContainer xmlns:annotation="http://schemas.microsoft.com/ado/2009/02/edm/annotation" Name="InstanceContainer" m:IsDefaultEntityContainer="true" annotation:LazyLoadingEnabled="false"></span></div>

<div style="margin-left:1in;margin-right:0in;"><span style="color:#000000;"><EntitySet Name="Customer" EntityType="northwind.Customer"/></span></div>

<div style="margin-left:1.5in;margin-right:0in;"><span style="color:#000000;">…</span></div>

==== {{anchor|Toc489521113}} AssociationSets ====



Within OData2SPARQL we construct one AssociationSet for each Association, with the same name as the Association to which it is related.


<div style="margin-left:1in;margin-right:0in;"><span style="color:#000000;"><EntityContainer xmlns:annotation="http://schemas.microsoft.com/ado/2009/02/edm/annotation" Name="InstanceContainer" m:IsDefaultEntityContainer="true" annotation:LazyLoadingEnabled="false"></span></div>

<div style="margin-left:1in;margin-right:0in;"><span style="color:#000000;">…</span></div>

<div style="margin-left:1in;margin-right:0in;"><span style="color:#000000;"><AssociationSet Name="Customer_orders" Association="northwind.Customer_orders"></span></div>

<div style="margin-left:1in;margin-right:0in;"><span style="color:#000000;"><End EntitySet="Customer" Role="Customer"/></span></div>

<div style="margin-left:1in;margin-right:0in;"><span style="color:#000000;"><End EntitySet="Order" Role="Order"/></span></div>

<div style="margin-left:1in;margin-right:0in;"><span style="color:#000000;"></AssociationSet></span></div>

<div style="margin-left:1in;margin-right:0in;"><span style="color:#000000;">…</span></div>

=== {{anchor|Toc489521114}} Cardinality ===

One of RDF’s attractive features is that the model is not limited to the 3NF or above inherent in any RDBMS. However OData makes the following assumptions:


Properties 

All properties take a single scalar (maybe nullable) value. If multiple values are required then this needs to be mapped to collections, which appeared in ODataV3

==== NavigationProperties  ====

All navigation properties (aka objectproperties) require their cardinality to be defined. The cardinality of both ends of the association need to be specified as shown in this example:


<div style="margin-left:0.5in;margin-right:0in;"><span style="color:#000000;"><Association&nbsp;Name="managesOrder"></span></div>

<div style="margin-left:1in;margin-right:0in;"><span style="color:#000000;"><End&nbsp;Type="northwind.Employee"&nbsp;</span><span style="color:#000000;">'''Multiplicity="0..1"'''</span><span style="color:#000000;">&nbsp;Role="Employee"/></span></div>

<div style="margin-left:1in;margin-right:0in;"><span style="color:#000000;"><End&nbsp;Type="northwind.Order"&nbsp;</span><span style="color:#000000;">'''Multiplicity="*"'''</span><span style="color:#000000;">&nbsp;Role="Order"/></span></div>

<div style="margin-left:0.5in;margin-right:0in;"><span style="color:#000000;"></Association></span></div>


OData will use this cardinality when returning its resultSets. For example if we are returning Orders associated with Employees, but there is only one order, OData will still return this as a list with one value. Conversely if we are returning Employees associated with an Order, OData will return this as a single value (or empty since it is optional). 


This might appear obvious, but the distinction becomes important when using HTML5/JavaScript development environments that uses bindings based on the OData query path. If an HTML5 control, such as an Input cell, expects to be bound to a single value (such as Employee), it cannot be bound to multiple values. Similarly an HTML5 control, such as a table or list, expects to be bound to a list of values (such as an Employee’s Orders) even if the list contains only one value.


Odata2sparql will retrieve any defined cardinality from the model. The query that performs this deduction is the http://inova8.com/OData4sparql#associationQuerywhich returns the following


* <span style="color:#000080;">?maxDomainCardinality</span>: the max cardinality associated with the domain of the property
* <span style="color:#000080;">?minDomainCardinality</span>: the min cardinality associated with the domain of the property 
* <span style="color:#000080;">?domainCardinality:</span> the cardinality associated with the domain of the property 
* <span style="color:#000080;">?maxRangeCardinality</span>: the max cardinality associated with the range of the property
* <span style="color:#000080;">?minRangeCardinality:</span> the min cardinality associated with the range of the property 
* <span style="color:#000080;">?rangeCardinality:</span> the cardinality associated with the range of the property 





This query uses the following pattern to identify the cardinality:


<div style="margin-left:0.5in;margin-right:0in;"><span style="color:#800080;">'''OPTIONAL'''</span>{ </div>

<div style="margin-left:1in;margin-right:0in;"><span style="color:#000080;">?domain</span> rdfs:subClassOf <span style="color:#000080;">?minrdomainestriction</span> .</div>

<div style="margin-left:1in;margin-right:0in;"><span style="color:#000080;">?minrdomainestriction</span> rdf:type owl:Restriction .</div>

<div style="margin-left:1in;margin-right:0in;"><span style="color:#000080;">?minrdomainestriction</span> owl:onProperty <span style="color:#000080;">?property</span> .</div>

<div style="margin-left:1in;margin-right:0in;"><span style="color:#000080;">?minrdomainestriction</span> owl:minCardinality <span style="color:#000080;">?minDomainCardinality</span></div>

<div style="margin-left:0.5in;margin-right:0in;">}</div>


Therefore OData2sparql assumes the cardinality will be declared explicitly within the ontology. Of course that will not always be the case, so OData2sparql will deduce the corresponding mappings as follows:



{| align="center" style="border-spacing:0;width:5.125in;"
|-
| style="border:1pt solid #000000;padding-top:0in;padding-bottom:0in;padding-left:0.075in;padding-right:0.075in;" | <span style="color:#000000;">'''&nbsp;'''</span>
| align=center style="border-top:1pt solid #000000;border-bottom:1pt solid #000000;border-left:none;border-right:1pt solid #000000;padding-top:0in;padding-bottom:0in;padding-left:0.075in;padding-right:0.075in;" | <span style="color:#000000;">'''&nbsp;'''</span>
| colspan="3"  align=center style="border-top:1pt solid #000000;border-bottom:1pt solid #000000;border-left:none;border-right:1pt solid #000000;padding-top:0in;padding-bottom:0in;padding-left:0.075in;padding-right:0.075in;" | <span style="color:#000000;">'''Min-Cardinality'''</span>
|-
| style="border-top:none;border-bottom:1pt solid #000000;border-left:1pt solid #000000;border-right:1pt solid #000000;padding-top:0in;padding-bottom:0in;padding-left:0.075in;padding-right:0.075in;" | <span style="color:#000000;">'''&nbsp;'''</span>
| align=center style="border-top:none;border-bottom:1pt solid #000000;border-left:none;border-right:1pt solid #000000;padding-top:0in;padding-bottom:0in;padding-left:0.075in;padding-right:0.075in;" | <span style="color:#000000;">'''&nbsp;'''</span>
| align=center style="border-top:none;border-bottom:1pt solid #000000;border-left:none;border-right:1pt solid #000000;padding-top:0in;padding-bottom:0in;padding-left:0.075in;padding-right:0.075in;" | <span style="color:#000000;">'''Undef'''</span>
| align=center style="border-top:none;border-bottom:1pt solid #000000;border-left:none;border-right:1pt solid #000000;padding-top:0in;padding-bottom:0in;padding-left:0.075in;padding-right:0.075in;" | <span style="color:#000000;">'''0'''</span>
| align=center style="border-top:none;border-bottom:1pt solid #000000;border-left:none;border-right:1pt solid #000000;padding-top:0in;padding-bottom:0in;padding-left:0.075in;padding-right:0.075in;" | <span style="color:#000000;">'''1'''</span>
|-
| align=center style="border-top:none;border-bottom:1pt solid #000000;border-left:1pt solid #000000;border-right:1pt solid #000000;padding-top:0in;padding-bottom:0in;padding-left:0.075in;padding-right:0.075in;" | <span style="color:#000000;">'''Max-Cardinality'''</span>
| align=center style="border-top:none;border-bottom:1pt solid #000000;border-left:none;border-right:1pt solid #000000;padding-top:0in;padding-bottom:0in;padding-left:0.075in;padding-right:0.075in;" | <span style="color:#000000;">'''Undef'''</span>
| align=center style="border-top:none;border-bottom:1pt solid #000000;border-left:none;border-right:1pt solid #000000;padding-top:0in;padding-bottom:0in;padding-left:0.075in;padding-right:0.075in;" | <span style="color:#000000;"><default></span>
| align=center style="border-top:none;border-bottom:1pt solid #000000;border-left:none;border-right:1pt solid #000000;padding-top:0in;padding-bottom:0in;padding-left:0.075in;padding-right:0.075in;" | <span style="color:#000000;">0..*</span>
| align=center style="border-top:none;border-bottom:1pt solid #000000;border-left:none;border-right:1pt solid #000000;padding-top:0in;padding-bottom:0in;padding-left:0.075in;padding-right:0.075in;" | <span style="color:#000000;">1..*</span>
|- style="border-top:none;border-bottom:1pt solid #000000;border-left:none;border-right:1pt solid #000000;padding-top:0in;padding-bottom:0in;padding-left:0.075in;padding-right:0.075in;"
| align=center| <span style="color:#000000;">'''1'''</span>
| align=center| <span style="color:#0000c0;">0..1</span>
| align=center| <span style="color:#0000c0;">0..1</span>
| align=center| <span style="color:#000000;">1..1</span>
|- style="border-top:none;border-bottom:1pt solid #000000;border-left:none;border-right:1pt solid #000000;padding-top:0in;padding-bottom:0in;padding-left:0.075in;padding-right:0.075in;"
| align=center| <span style="color:#000000;">'''<nowiki>*</nowiki>'''</span>
| align=center| <span style="color:#000000;">0..*</span>
| align=center| <span style="color:#000000;">0..*</span>
| align=center| <span style="color:#000000;">1..*</span>
|-
|}


Where the <default> takes the following values* ObjectProperties: 0..1
* InverseProperties: 1..*



== OData to SPARQL Query Mapping ==



The OData query consists of two parts:* ResourcePath: this defines the particular entity or entityset that is to be return.
** EntitySet , for example /Persons
** Entity, for example /Persons(‘JohnDoe’)
** Entity/NavigationProperty, for example /Persons(‘JohnDoe’)/children
* QueryOptions: these provide query options. Along with filtering and limiting the resultSet, OData query options include the ability to expand some entities, and define which properties of an entity to be returned.
** $skip, will skip a number of <u>entities</u>, note not records
** $top, will return only the top x <u>entities</u>
** $expand, allows expanding a navigationproperty to include the resultant entities. Note that this can be nested. For example
*** $expand=children, would include the children
*** $expand =children($expand=children) would include the grandchildren
** $select, specifies the properties to be include, rather than defaulting to all (or *)
** $filter, specifies a condition on the properties that limits the resultset
** $orderby, specifies the order that the resultSet will be returned



=== {{anchor|Toc489521115}} ResourcePath mapping to SPARQL ===



The function of the ResoourecPath is to designate the entityset or Entity that is to be explored further. The equivalent SPARQL queries are as follows:

==== {{anchor|Toc489521116}} EntitySet resourcePath ====



<div style="margin-left:0.5in;margin-right:0in;">OData: …/Entityset</div>


<div style="margin-left:0.5in;margin-right:0in;">SPARQL: </div>

<div style="margin-left:0.5in;margin-right:0in;">{ </div>

<div style="margin-left:1in;margin-right:0in;">?entity ?property ?value .</div>

<div style="margin-left:1in;margin-right:0in;">{ #resourcePath</div>

<div style="margin-left:0.5in;margin-right:0in;">?entity a ?EntitySet .</div>

<div style="margin-left:1.5in;margin-right:0in;">?entityset (rdfs:subClassOf)* :EntitySet .</div>

}

<div style="margin-left:0.5in;margin-right:0in;">}</div>


Note that instead of specifying the SPARQL1.1 path pattern, one could list the classes that are subClassesOf :EntitySet since they are already declared in the $metadata, as follows


<div style="margin-left:0.5in;margin-right:0in;">SPARQL: </div>

<div style="margin-left:0.5in;margin-right:0in;">{ </div>

<div style="margin-left:1in;margin-right:0in;">?entity ?property ?value .</div>

<div style="margin-left:0.5in;margin-right:0in;">{ #resourcePath</div>

<div style="margin-left:1.5in;margin-right:0in;">?entity a ?EntitySet .</div>

<div style="margin-left:1.5in;margin-right:0in;">VALUES(?entityset){ (:EntitySet)(:subClassOfEntitySet)…(:subClassOfEntitySet)}</div>

}

<div style="margin-left:0.5in;margin-right:0in;">}</div>

==== {{anchor|Toc489521117}} Entity resourcePath ====

<div style="margin-left:0.5in;margin-right:0in;"></div>

<div style="margin-left:0.5in;margin-right:0in;">OData: …/Entityset(entityKey)</div>


<div style="margin-left:0.5in;margin-right:0in;">SPARQL: </div>

<div style="margin-left:0.5in;margin-right:0in;">{</div>

<div style="margin-left:0.5in;margin-right:0in;">?entity ?property ?value .</div>

<div style="margin-left:1in;margin-right:0in;">{ #resourcePath</div>

<div style="margin-left:0.5in;margin-right:0in;">VALUE(?entity){(:entityKey)} . </div>

<div style="margin-left:0.5in;margin-right:0in;">}</div>

<div style="margin-left:0.5in;margin-right:0in;">}</div>

==== {{anchor|Toc489521118}} Entity/NavigationProperty resourcePath ====



<div style="margin-left:0.5in;margin-right:0in;">OData: …/Entityset(entityKey)/navigationProperty</div>


<div style="margin-left:0.5in;margin-right:0in;">SPARQL: </div>

<div style="margin-left:0.5in;margin-right:0in;">{</div>

<div style="margin-left:1in;margin-right:0in;">?entity ?property ?value .</div>

<div style="margin-left:1in;margin-right:0in;">{ #resourcePath</div>

<div style="margin-left:1.5in;margin-right:0in;">?entityKey ?navigationProperty ?entity .</div>

<div style="margin-left:1in;margin-right:0in;">VALUE(?entityKey){(:entityKey)} . </div>

<div style="margin-left:1in;margin-right:0in;">}</div>

<div style="margin-left:0.5in;margin-right:0in;">}</div>


Note that the navigationProperty is equivalent to an owl:ObjectProperty.

=== {{anchor|Toc489521119}} QueryOptions mapping to SPARQL ===

==== {{anchor|Toc489521120}} TOP and SKIP mapping to SPARQL ====



The $top and $skip options limit the number of entities returned. Therefore these options are applied to the resourcePath SPARQL as follows:


<div style="margin-left:0.5in;margin-right:0in;">OData: …&$top=:top&$skip=:skip</div>

<div style="margin-left:0.5in;margin-right:0in;">SPARQL:</div>

<div style="margin-left:0.5in;margin-right:0in;">{</div>

<div style="margin-left:1in;margin-right:0in;"><nowiki>#resourcePath graph pattern</nowiki></div>

<div style="margin-left:0.5in;margin-right:0in;">} </div>

<div style="margin-left:1in;margin-right:0in;">LIMIT :top OFFSET :skip</div>


Note that these options only apply when the resourcePath will return multiple entities. That is either an Entityset, or an Entity/navigationProperty that returns multiple values.

==== {{anchor|Toc489521121}} Expand mapping to SPARQL ====



<div style="margin-left:0.5in;margin-right:0in;">OData: …&$expand=navProp1($expand=navProp11…),navProp2…</div>

<div style="margin-left:0.5in;margin-right:0in;">SPARQL:</div>

<div style="margin-left:0.5in;margin-right:0in;">{</div>

<div style="margin-left:1in;margin-right:0in;">?entity ?property ?value .</div>


<div style="margin-left:1in;margin-right:0in;">OPTIONAL{ #expandLevel1</div>

<div style="margin-left:1in;margin-right:0in;">?entity ?navProp1 ?entitynavProp1 .</div>

<div style="margin-left:1in;margin-right:0in;">?entitynavProp1 ?entitynavProp1_property ?entitynavProp1_value .</div>

<div style="margin-left:1in;margin-right:0in;">OPTIONAL{ #expandLevel2</div>

<div style="margin-left:1in;margin-right:0in;">?entitynavProp1 ?navProp11 ?entitynavProp1navProp11 .</div>

<div style="margin-left:2in;margin-right:0in;">?entitynavProp1navProp11 ?entitynavProp1navProp11_property ?entitynavProp1navProp11_value</div>

<div style="margin-left:1in;margin-right:0in;">{</div>

<div style="margin-left:1in;margin-right:0in;">…</div>

<div style="margin-left:1in;margin-right:0in;">}</div>

<div style="margin-left:1in;margin-right:0in;">}</div>

<div style="margin-left:1in;margin-right:0in;">}</div>

<div style="margin-left:1in;margin-right:0in;">OPTIONAL{ #expandLevel1</div>

<div style="margin-left:1in;margin-right:0in;">?entity ?navProp2 ?entitynavProp2 .</div>

<div style="margin-left:1in;margin-right:0in;">?entitynavProp2 ?entitynavProp2_property ?entitynavProp2_value .</div>

<div style="margin-left:1in;margin-right:0in;">OPTIONAL{ #expandLevel2</div>

<div style="margin-left:1in;margin-right:0in;">…</div>

<div style="margin-left:1in;margin-right:0in;">}</div>

<div style="margin-left:1in;margin-right:0in;">}</div>

<div style="margin-left:1in;margin-right:0in;">…</div>

<div style="margin-left:1in;margin-right:0in;">{</div>

<div style="margin-left:1.5in;margin-right:0in;"><nowiki>#resourcePath graph pattern</nowiki></div>

<div style="margin-left:1in;margin-right:0in;">} </div>

<div style="margin-left:0.5in;margin-right:0in;">}</div>


Note that the expand graph patterns are qualified as ‘OPIONAL’ because we would not want to restrict the entity resultSet to be just those that have all of the expanded terms. However this will be modified later when a $filter is applied to properties of expanded entities. In these cases it is assumed that the property value, and hence the expanded entity, must exist to participate in the filter condition

==== {{anchor|Toc489521122}} Select mapping to SPARQL ====



So far it has been assumed that all properties of an entity, or equivalently all DatatypeProperties of a resource, will be returned. In practice the returned datatypeProperties are restricted to those that belong to the entityset. 


Thus the general graph pattern is modified to limit the properties returned to those that have been designated in the $metadata to belong to the entitySet’s EntityType or baseType of the EntityType. This is achieved by adding the VALUES(?property) clause as follows:


<div style="margin-left:0.5in;margin-right:0in;">OData: …/Entityset(entityKey)/navigationProperty</div>


<div style="margin-left:0.5in;margin-right:0in;">SPARQL: </div>

<div style="margin-left:0.5in;margin-right:0in;">{</div>

<div style="margin-left:1in;margin-right:0in;">?entity ?property ?value .</div>

<div style="margin-left:1in;margin-right:0in;">VALUES(?property){(:property1),{:property2),….{:propertyN)} .</div>

<div style="margin-left:1in;margin-right:0in;">{ </div>

<div style="margin-left:1.5in;margin-right:0in;"><nowiki>#resourcePath</nowiki></div>

<div style="margin-left:1in;margin-right:0in;">}</div>

<div style="margin-left:0.5in;margin-right:0in;">}</div>


Now if the OData query is modified with a $select query option as follows, the corresponding SPARQL is modified to restrict the properties to the selection:


<div style="margin-left:0.5in;margin-right:0in;">OData: …&$select=propertyA, propertyB</div>


<div style="margin-left:0.5in;margin-right:0in;">SPARQL: </div>

<div style="margin-left:0.5in;margin-right:0in;">{</div>

<div style="margin-left:1in;margin-right:0in;">?entity ?property ?value .</div>

<div style="margin-left:1in;margin-right:0in;">VALUES(?property){(:propertyA),{:propertyB)} .</div>

<div style="margin-left:1in;margin-right:0in;">{ </div>

<div style="margin-left:1.5in;margin-right:0in;"><nowiki>#resourcePath</nowiki></div>

<div style="margin-left:1in;margin-right:0in;">}</div>

<div style="margin-left:0.5in;margin-right:0in;">}</div>

This pattern also applies to the $select options applied to expanded entities. 

==== {{anchor|Toc489521123}} FILTER mapping to SPARQL ====



The objective of the $filter option is to restrict the entities returned in the resultSet to those that satisfy the query condition. Thus the filter is applied to the #resourcePath graph pattern as shown below:


<div style="margin-left:0.5in;margin-right:0in;">OData: …&$filter=filterExpression(propertyA, propertyB, …)</div>


<div style="margin-left:0.5in;margin-right:0in;">SPARQL: </div>

<div style="margin-left:0.5in;margin-right:0in;">{</div>

<div style="margin-left:1in;margin-right:0in;">…</div>

<div style="margin-left:1in;margin-right:0in;">{ </div>

<div style="margin-left:1.5in;margin-right:0in;"><nowiki>#filterExpression(?propertyA_value, ?propertyB_value, …)</nowiki></div>

<div style="margin-left:1.5in;margin-right:0in;">?entity :propertyA ?propertyA_value .</div>

<div style="margin-left:1.5in;margin-right:0in;">?entity :propertyB ?propertyB_value .</div>

<div style="margin-left:1.5in;margin-right:0in;">…</div>


<div style="margin-left:1.5in;margin-right:0in;"><nowiki>#resourcePath</nowiki></div>

<div style="margin-left:1in;margin-right:0in;">}</div>

<div style="margin-left:0.5in;margin-right:0in;">}</div>

Note that the corresponding filterExpression will use the values of the property found in the triple pattern of the form

<div style="margin-left:0in;margin-right:0in;">?entity :property ?property_value .</div>


This pattern also applies to the $filter options applied to expanded entities. However there are additional factors when a $filter is applied to an expanded entity:


# The OPTIONAL applied to the expanded entity graph pattern cannot be applied
# The expanded graph pattern needs to be included into the #resourcePath query as the filter needs to restrict the entitySets to when the $expand are applied





<div style="margin-left:0.5in;margin-right:0in;">OData: …&$expand=navProp1($filter=filterExpression11(propertyA, propertyB, …) )…</div>

<div style="margin-left:0.5in;margin-right:0in;">SPARQL:</div>

<div style="margin-left:0.5in;margin-right:0in;">{</div>

<div style="margin-left:1in;margin-right:0in;">?entity ?property ?value .</div>

<div style="margin-left:1in;margin-right:0in;">{ #expandLevel1</div>

<div style="margin-left:1in;margin-right:0in;">?entity ?navProp1 ?entitynavProp1 .</div>

<div style="margin-left:1in;margin-right:0in;">?entitynavProp1 ?entitynavProp1_property ?entitynavProp1_value .</div>


<div style="margin-left:1.5in;margin-right:0in;"><nowiki>#filterExpression</nowiki></div>

<div style="margin-left:1.5in;margin-right:0in;">filterExpression(?entitynavProp1propertyA_value, ?entitynavProp1propertyB_value …)</div>

<div style="margin-left:1.5in;margin-right:0in;">?entitynavProp1 :propertyA ?entitynavProp1propertyA_value .</div>

<div style="margin-left:1.5in;margin-right:0in;">?entitynavProp1 :propertyB ?entitynavProp1propertyB_value .</div>

<div style="margin-left:1in;margin-right:0in;">…</div>

<div style="margin-left:1in;margin-right:0in;">}</div>

<div style="margin-left:1in;margin-right:0in;">…</div>

<div style="margin-left:1in;margin-right:0in;">{</div>

<div style="margin-left:1.5in;margin-right:0in;">SELECT ?entity</div>

<div style="margin-left:1.5in;margin-right:0in;">{</div>

<div style="margin-left:2in;margin-right:0in;">{ #expandLevel1</div>

<div style="margin-left:2in;margin-right:0in;">?entity ?navProp1 ?entitynavProp1 .</div>

<div style="margin-left:2in;margin-right:0in;"><nowiki>#filterExpression</nowiki></div>

<div style="margin-left:2.5in;margin-right:0in;">filterExpression(?entitynavProp1propertyA_value, ?entitynavProp1propertyB_value …)</div>

<div style="margin-left:2.5in;margin-right:0in;">?entitynavProp1 :propertyA ?entitynavProp1propertyA_value .</div>

<div style="margin-left:2.5in;margin-right:0in;">?entitynavProp1 :propertyB ?entitynavProp1propertyB_value .</div>

<div style="margin-left:2in;margin-right:0in;">…</div>

<div style="margin-left:2in;margin-right:0in;">}</div>


<div style="margin-left:2in;margin-right:0in;"><nowiki>#resourcePath graph pattern</nowiki></div>

<div style="margin-left:1.5in;margin-right:0in;">}</div>

<div style="margin-left:1in;margin-right:0in;">} </div>

<div style="margin-left:0.5in;margin-right:0in;">}</div>


Note that now a SELECT clause is added to the resourcePath query as we now want to restrict the resultSet from the resourcePath to those entities that satisfy the filterExpression condition.

=== {{anchor|Toc489521124}} Constructing the Results ===



SPARQL:


<div style="margin-left:0.5in;margin-right:0in;">CONSTRUCT {</div>

<div style="margin-left:0.5in;margin-right:0in;"><nowiki>#targetEntityIdentifier</nowiki></div>

<div style="margin-left:0.5in;margin-right:0in;">?entity <http://targetEntity> true .</div>

<div style="margin-left:0.5in;margin-right:0in;"><nowiki>#constructType</nowiki></div>

<div style="margin-left:0.5in;margin-right:0in;">?entity a :EntitySet .</div>

<div style="margin-left:0.5in;margin-right:0in;"><nowiki>#constructPath</nowiki></div>

<div style="margin-left:0.5in;margin-right:0in;">?entity ?property ?property_value .</div>

<div style="margin-left:0.5in;margin-right:0in;"><nowiki>#constructExpandSelect</nowiki></div>

<div style="margin-left:0.5in;margin-right:0in;">}</div>

=== {{anchor|Toc439401386}} {{anchor|Toc489521125}} Anatomy of Generated Queries ===

The generic structure of a generated SPARQL query mapped from an OData URI is as follows:


<div style="margin-left:0.5in;margin-right:0in;">CONSTRUCT {</div>

<div style="margin-left:0.5in;margin-right:0in;">'''''<nowiki>#The collection that is being queried</nowiki>'''''</div>

<div style="margin-left:0.5in;margin-right:0in;">'''''<nowiki>#The additional properties requested in the $expand section</nowiki>'''''</div>

<div style="margin-left:0.5in;margin-right:0in;">WHERE { </div>

<div style="margin-left:0.5in;margin-right:0in;">'''''<nowiki>#select all triples about this instance</nowiki>'''''</div>

<div style="margin-left:1in;margin-right:0in;">'''''<nowiki>#limit predicates to those specified in the metadata</nowiki>'''''</div>

<div style="margin-left:0.5in;margin-right:0in;">{ '''''<nowiki>#select entities of interest</nowiki>'''''</div>

<div style="margin-left:1in;margin-right:0in;">SELECT ?entity </div>

<div style="margin-left:1.5in;margin-right:0in;">WHERE { </div>

<div style="margin-left:1in;margin-right:0in;">'''''<nowiki>#find associated entities corresponding to entity or entity set defined in the resourcepath</nowiki>'''''</div>

<div style="margin-left:1.5in;margin-right:0in;">}</div>

<div style="margin-left:1in;margin-right:0in;">}</div>

<div style="margin-left:0.5in;margin-right:0in;">}</div>

== {{anchor|Toc489521126}} OData4SPARQL Vocabulary ==

The OData4SPARQL vocabulary adds some specific classes and properties necessary to model the datasets published by oadat2sparql beyond the imported vocabularies:


<div style="margin-left:0.5in;margin-right:0in;"><http://inova8.com/OData4sparql></div>

<div style="margin-left:0.5in;margin-right:0in;">rdf:type owl:Ontology ;</div>

<div style="margin-left:0.5in;margin-right:0in;">owl:imports <http://spinrdf.org/spin> ;</div>

<div style="margin-left:0.5in;margin-right:0in;">owl:imports <http://spinrdf.org/spl> ;</div>

<div style="margin-left:0.5in;margin-right:0in;">owl:imports <http://www.openrdf.org/config/sail> ;</div>

<div style="margin-left:0.5in;margin-right:0in;">owl:imports <http://www.w3.org/2004/02/skos/core> ;</div>

<div style="margin-left:0.5in;margin-right:0in;">.</div>

=== {{anchor|Toc489521127}} Classes ===

==== {{anchor|Toc489521128}} OData4SPARQL:Dataset ====



A dataset is the entity that is published by the OData service. As such it is also the location of various properties required to complete the definition of the service.


<div style="margin-left:0.5in;margin-right:0in;">OData4sparql:Dataset</div>

<div style="margin-left:0.5in;margin-right:0in;">rdf:type owl:Class ;</div>

<div style="margin-left:0.5in;margin-right:0in;">rdfs:label "OData4Sparql Dataset" ;</div>

<div style="margin-left:0.5in;margin-right:0in;">rdfs:subClassOf void:Dataset ;</div>

<div style="margin-left:0.5in;margin-right:0in;">.</div>

==== {{anchor|Toc489521129}} OData4SPARQL:Metadata ====



An entity that acts as a container for a set of metadata queries used to initialize the service. OData4sparql:RDFSModel is predefined in <http://inova8.com/OData4sparql> and used as the default.


<div style="margin-left:0in;margin-right:0in;">OData4sparql:Metadata</div>

<div style="margin-left:0.5in;margin-right:0in;">rdf:type owl:Class ;</div>

<div style="margin-left:0.5in;margin-right:0in;">rdfs:label "Metadata" ;</div>

<div style="margin-left:0.5in;margin-right:0in;">rdfs:subClassOf owl:Thing ;</div>

<div style="margin-left:0.5in;margin-right:0in;">.</div>

==== {{anchor|Toc489521130}} OData4SPARQL:Operation ====



An operation is a packaged SPARQL SELECT query that is published by the OData service that includes this operation within its vocabulary graphs. The SPARQL select is defined a SPIN property.


<div style="margin-left:0.5in;margin-right:0in;">OData4sparql:Operation</div>

<div style="margin-left:0.5in;margin-right:0in;">rdf:type owl:Class ;</div>

<div style="margin-left:0.5in;margin-right:0in;">rdfs:label "Operation" ;</div>

<div style="margin-left:0.5in;margin-right:0in;">rdfs:subClassOf spin:SelectTemplate ;</div>

<div style="margin-left:0.5in;margin-right:0in;">rdfs:subClassOf owl:Thing ;</div>

<div style="margin-left:0.5in;margin-right:0in;">.</div>


For a OData4sparql:Operation to be published in the OData2sparql metamodel, they need to be declared following the SPIN model for a spin:SelectTemplate, since OData4sparql:Operation are defined as a rdfs:subClassOf spin:SelectTemplate* OData4sparql operations&nbsp;MUST have exactly one references to a&nbsp;base query
* OData4sparql operations&nbsp; MAY have one or multiple references to&nbsp;arguments&nbsp;(constraint), which become arguments within OData
* OData4sparql operations&nbsp;MUST have one or more variables in the sp:resultVariables each of which should define the corresponding spl:predicate so that this pseudo-entitySet can be linked to the remainder of the OData model
* a&nbsp;base query&nbsp;can be referenced by one or multiple&nbsp;OData4sparql operations&nbsp;





The&nbsp;[http://spinrdf.org/ SPIN]&nbsp;vocabulary is being used for representing the OData4SPARQLOperation query objects. Since SPIN comes already with an RDF based representation, query objects are being stored as a set of triples.

===== Conventions =====

To be treated as a first class query object by the back-end, it must meet the following conditions:* the&nbsp;base query&nbsp;MUST be typed at least with the SPIN superclass&nbsp;sp:Query&nbsp;and MUST have a property&nbsp;sp:text&nbsp;(storing the plain query string).
* the executable&nbsp;query template&nbsp;MUST be typed at least with the SPIN superclass&nbsp;OData4sparql:Operation and MUST have a property&nbsp;spin:body&nbsp;referencing the base query.
* the&nbsp;template arguments&nbsp;MUST be typed at least with the SPIN superclass&nbsp;spin:Argument&nbsp;and MUST have a property&nbsp;spl:predicate. The local name of the URI referenced by the&nbsp;spl:predicate&nbsp;determines the variable to be bound within the query.
* In the spirit of linked data, the SPIN vocabulary can be mixed with other vocabularies e.g. by adding comments or domain specific categorization using vocabularies such as SKOS.



==== {{anchor|Toc489521131}} OData4SPARQL:Prefix ====



A prefix that contains both a URL and a prefix used to create QNames within models


<div style="margin-left:0.5in;margin-right:0in;">OData4sparql:Prefix</div>

<div style="margin-left:0.5in;margin-right:0in;">rdf:type owl:Class ;</div>

<div style="margin-left:0.5in;margin-right:0in;">rdfs:comment "A prefix that contains both a URL and a prefix used to create QNames within models" ;</div>

<div style="margin-left:0.5in;margin-right:0in;">rdfs:label "Prefix" ;</div>

<div style="margin-left:0.5in;margin-right:0in;">rdfs:subClassOf owl:Thing ;</div>

<div style="margin-left:0.5in;margin-right:0in;">.</div>

==== {{anchor|Toc489521132}} OData4SPARQL:Profile ====



Instances of Profile are used to shape the generated SPARQL query, since different SPARQL endpoints behave differently (and adversely) to the same SPARQL.


<div style="margin-left:0.5in;margin-right:0in;">OData4sparql:Profile</div>

<div style="margin-left:0.5in;margin-right:0in;">rdf:type owl:Class ;</div>

<div style="margin-left:0.5in;margin-right:0in;">rdfs:label "Profile" ;</div>

<div style="margin-left:0.5in;margin-right:0in;">rdfs:subClassOf owl:Thing ;</div>

<div style="margin-left:0.5in;margin-right:0in;">.</div>

Current instances include:* OData4sparql:ALLEGROGRAPHALLEGROGRAPH
* OData4sparql:DEFAULTDEFAULT
* OData4sparql:JENAJENA
* OData4sparql:SPARQL10SPARQL10
* OData4sparql:SPARQL11SPARQL11
* OData4sparql:TOPQUADRANTTOPQUADRANT
* OData4sparql:VIRTUOSOVIRTUOSO



=== {{anchor|Toc489521133}} Properties ===

==== {{anchor|Toc489521134}} OData4sparql:dataRepository ====



The value of OData4sparql:dataRepository defines an instance of a Repository that provides the data for the service


<div style="margin-left:0.5in;margin-right:0in;">OData4sparql:dataRepository</div>

<div style="margin-left:0.5in;margin-right:0in;">rdf:type owl:ObjectProperty ;</div>

<div style="margin-left:0.5in;margin-right:0in;">rdfs:domain OData4sparql:Dataset ;</div>

<div style="margin-left:0.5in;margin-right:0in;">rdfs:label "data repository" ;</div>

<div style="margin-left:0.5in;margin-right:0in;">rdfs:range rep:Repository ;</div>

<div style="margin-left:0.5in;margin-right:0in;">. </div>

==== {{anchor|Toc489521135}} OData4sparql:datasetPrefix ====



A OData4sparql:dataPrefix defines an instance of a prefix that will be used by the service of the dataset to which it is attached.


<div style="margin-left:0.5in;margin-right:0in;">OData4sparql:datasetPrefix</div>

<div style="margin-left:0.5in;margin-right:0in;">rdf:type owl:ObjectProperty ;</div>

<div style="margin-left:0.5in;margin-right:0in;">rdfs:domain void:Dataset ;</div>

<div style="margin-left:0.5in;margin-right:0in;">rdfs:label "dataset prefix" ;</div>

<div style="margin-left:0.5in;margin-right:0in;">rdfs:range OData4sparql:Prefix ;</div>

<div style="margin-left:0.5in;margin-right:0in;">. </div>

==== {{anchor|Toc489521136}} OData4sparql:defaultPrefix ====



A OData4sparql:defaultPrefix defines an instance of a prefix that will be used by the service of the dataset as the default prefix.


<div style="margin-left:0.5in;margin-right:0in;">OData4sparql:defaultPrefix</div>

<div style="margin-left:0.5in;margin-right:0in;">rdf:type owl:ObjectProperty ;</div>

<div style="margin-left:0.5in;margin-right:0in;">rdfs:domain void:Dataset ;</div>

<div style="margin-left:0.5in;margin-right:0in;">rdfs:label "default prefix" ;</div>

<div style="margin-left:0.5in;margin-right:0in;">rdfs:range OData4sparql:Prefix ;</div>

<div style="margin-left:0.5in;margin-right:0in;">.</div>

==== {{anchor|Toc489521137}} OData4sparql:defaultQueryLimit ====



A OData4sparql:defaultQueryLimit is an integer value used to limit the queries. It can be overridden by a $top OData query option defines an instance of a prefix that will be used by the service of the dataset as the default prefix.


<div style="margin-left:0.5in;margin-right:0in;">OData4sparql:defaultQueryLimit</div>

<div style="margin-left:0.5in;margin-right:0in;">rdf:type owl:DatatypeProperty ;</div>

<div style="margin-left:0.5in;margin-right:0in;">rdfs:domain rep:RepositoryImpl ;</div>

<div style="margin-left:0.5in;margin-right:0in;">rdfs:label "default query limit" ;</div>

<div style="margin-left:0.5in;margin-right:0in;">rdfs:range xsd:integer ;</div>

<div style="margin-left:0.5in;margin-right:0in;">. </div>

==== {{anchor|Toc489521138}} OData4sparql:namespace ====



A URI that declares the namespace to be used for the service.


<div style="margin-left:0.5in;margin-right:0in;">OData4sparql:namespace</div>

<div style="margin-left:0.5in;margin-right:0in;">rdf:type owl:DatatypeProperty ;</div>

<div style="margin-left:0.5in;margin-right:0in;">rdfs:domain OData4sparql:Prefix ;</div>

<div style="margin-left:0.5in;margin-right:0in;">rdfs:label "namespace" ;</div>

<div style="margin-left:0.5in;margin-right:0in;">rdfs:range xsd:anyURI ;</div>

<div style="margin-left:0.5in;margin-right:0in;">. </div>

==== {{anchor|Toc489521139}} OData4sparql:prefix ====



Determines the list of prefixes and corresponding namespaces to be used in the endpoint


<div style="margin-left:0.5in;margin-right:0in;">OData4sparql:prefix</div>

<div style="margin-left:0.5in;margin-right:0in;">rdf:type owl:DatatypeProperty ;</div>

<div style="margin-left:0.5in;margin-right:0in;">rdfs:comment "Determines the list of prefixes and corresponding namespaces to be used in the endpoint" ;</div>

<div style="margin-left:0.5in;margin-right:0in;">rdfs:domain OData4sparql:Prefix ;</div>

<div style="margin-left:0.5in;margin-right:0in;">rdfs:label "prefix" ;</div>

<div style="margin-left:0.5in;margin-right:0in;">rdfs:range xsd:string ;</div>

<div style="margin-left:0.5in;margin-right:0in;">.</div>

==== {{anchor|Toc489521140}} OData4sparql:sparqlProfile ====



Profile of the SPAQL supported by this implementation. Does not belong with the dataset, as the data and vocabulary (ABox, TBox) can be via separate implementations


<div style="margin-left:0.5in;margin-right:0in;">OData4sparql:sparqlProfile</div>

<div style="margin-left:0.5in;margin-right:0in;">rdf:type owl:ObjectProperty ;</div>

<div style="margin-left:0.5in;margin-right:0in;">rdfs:domain rep:RepositoryImpl ;</div>

<div style="margin-left:0.5in;margin-right:0in;">rdfs:label "Profile of the SPARQL supported by this implementation. Does not belong with the dataset, as the data and vocabulary (ABox, and TBox) can be via separate implementations)" ;</div>

<div style="margin-left:0.5in;margin-right:0in;">rdfs:range OData4sparql:Profile ;</div>

<div style="margin-left:0.5in;margin-right:0in;">. </div>

==== {{anchor|Toc489521141}} OData4sparql:vocabularyRepository ====



The value of OData4sparql:vocabularyRepository defines an instance of a Repository that provides the vocabulary for the service


<div style="margin-left:0.5in;margin-right:0in;">OData4sparql:vocabularyRepository</div>

<div style="margin-left:0.5in;margin-right:0in;">rdf:type owl:ObjectProperty ;</div>

<div style="margin-left:0.5in;margin-right:0in;">rdfs:domain OData4sparql:Dataset ;</div>

<div style="margin-left:0.5in;margin-right:0in;">rdfs:label "vocabulary repository" ;</div>

<div style="margin-left:0.5in;margin-right:0in;">rdfs:range rep:Repository ;</div>

<div style="margin-left:0.5in;margin-right:0in;">.</div>

==== {{anchor|Toc489521142}} OData4sparql:vocabularyMetaModel ====



Defines which metaModel queries to be used which are in turn used to deduce the metadata that is to be published by the endpoint. The default is OData4sparql:OData4sparql:RDFSModel


<div style="margin-left:0.5in;margin-right:0in;">OData4sparql:vocabularyMetaModel</div>

<div style="margin-left:0.5in;margin-right:0in;">rdf:type owl:ObjectProperty ;</div>

<div style="margin-left:0.5in;margin-right:0in;">rdfs:comment "Defines which metaModel queries to be used which are in turn used to deduce the metadata that is to be published by the endpoint. The default is OData4sparql:OData4sparql:RDFSModel" ;</div>

<div style="margin-left:0.5in;margin-right:0in;">rdfs:domain OData4sparql:Dataset ;</div>

<div style="margin-left:0.5in;margin-right:0in;">rdfs:isDefinedBy <http://inova8.com/OData4sparql> ;</div>

<div style="margin-left:0.5in;margin-right:0in;">rdfs:label "vocabulary repository" ;</div>

<div style="margin-left:0.5in;margin-right:0in;">rdfs:range OData4sparql:Metadata ;</div>

<div style="margin-left:0.5in;margin-right:0in;">.</div>

==== {{anchor|Toc489521143}} OData4sparql:withRdfAnnotations ====



Set to true if the OData metadata to be annotated with the RDF descriptions


<div style="margin-left:0.5in;margin-right:0in;">odata4sparql:withRdfAnnotations</div>

<div style="margin-left:0.5in;margin-right:0in;">rdf:type owl:DatatypeProperty ;</div>

<div style="margin-left:0.5in;margin-right:0in;">rdfs:comment "true if the OData metadata to be annotated with the RDF descriptions" ;</div>

<div style="margin-left:0.5in;margin-right:0in;">rdfs:domain odata4sparql:Dataset ;</div>

<div style="margin-left:0.5in;margin-right:0in;">rdfs:isDefinedBy <http://inova8.com/odata4sparql> ;</div>

<div style="margin-left:0.5in;margin-right:0in;">rdfs:label "with RDF annotations" ;</div>

<div style="margin-left:0.5in;margin-right:0in;">rdfs:range xsd:boolean .</div>

==== {{anchor|Toc489521144}} OData4sparql:withSAPAnnotations ====



Set to true if the OData metadata to be annotated with the SAP descriptions (see [https://wiki.scn.sap.com/wiki/display/EmTech/SAP+Annotations+for+OData+Version+2.0%20 https://wiki.scn.sap.com/wiki/display/EmTech/SAP+Annotations+for+OData+Version+2.0] ) 


<div style="margin-left:0.5in;margin-right:0in;">odata4sparql:withSapAnnotations</div>

<div style="margin-left:0.5in;margin-right:0in;">rdf:type owl:DatatypeProperty ;</div>

<div style="margin-left:0.5in;margin-right:0in;">rdfs:comment "true if the OData metadata to be annotated with the SAP descriptions" ;</div>

<div style="margin-left:0.5in;margin-right:0in;">rdfs:domain odata4sparql:Dataset ;</div>

<div style="margin-left:0.5in;margin-right:0in;">rdfs:isDefinedBy <http://inova8.com/odata4sparql> ;</div>

<div style="margin-left:0.5in;margin-right:0in;">rdfs:label "with SAP annotations" ;</div>

<div style="margin-left:0.5in;margin-right:0in;">rdfs:range xsd:boolean .</div>

==== {{anchor|Toc489521145}} OData4sparql:UseBaseType ====



Set to true if the OData metadata to use baseType, false will flatten the classes so every class has its own primary key and full set of properties and associations.


<div style="margin-left:0.5in;margin-right:0in;">odata4sparql:useBaseType</div>

<div style="margin-left:0.5in;margin-right:0in;">rdf:type owl:DatatypeProperty ;</div>

<div style="margin-left:0.5in;margin-right:0in;">rdfs:comment "true if the OData metadata to use baseType, false will flatten the classes so every class has its own primary key and full set of properties and associations" ;</div>

<div style="margin-left:0.5in;margin-right:0in;">rdfs:domain odata4sparql:Dataset ;</div>

<div style="margin-left:0.5in;margin-right:0in;">rdfs:isDefinedBy <http://inova8.com/odata4sparql> ;</div>

<div style="margin-left:0.5in;margin-right:0in;">rdfs:label "use BaseType" ;</div>

<div style="margin-left:0.5in;margin-right:0in;">rdfs:range xsd:boolean ;</div>

<div style="margin-left:0.5in;margin-right:0in;">.</div>


==== OData4sparql:expandOperations ====



Set to true if operations to be implicitly included in a $expand=* query request. It does not inhibit the explicit expansion of an operation.


<div style="margin-left:0.5in;margin-right:0in;"><span style="color:#0000ff;"><u>odata4sparql:expandOperations</u></span></div>

<div style="margin-left:0.5in;margin-right:0in;">rdf:type owl:DatatypeProperty ;</div>

<div style="margin-left:0.5in;margin-right:0in;">rdfs:comment "True if operations to be implicitly included in a $expand=* query request. It does not inhibit the explicit expansion of an operation" ;</div>

<div style="margin-left:0.5in;margin-right:0in;">rdfs:domain odata4sparql:Dataset ;</div>

<div style="margin-left:0.5in;margin-right:0in;">rdfs:isDefinedBy <http://inova8.com/odata4sparql> ;</div>

<div style="margin-left:0.5in;margin-right:0in;">rdfs:label "expand Operations" ;</div>

<div style="margin-left:0.5in;margin-right:0in;">rdfs:range xsd:boolean ;</div>

<div style="margin-left:0.5in;margin-right:0in;">.</div>


==== OData4sparql:supportsLucene ====



Set to true if data repository supports Lucene style searching as found in RDF4J, otherwise REGEX will be used to support $search option


<div style="margin-left:0.5in;margin-right:0in;"></div>

<div style="margin-left:0.5in;margin-right:0in;">odata4sparql:supportsLucene</div>

<div style="margin-left:0.5in;margin-right:0in;">rdf:type owl:DatatypeProperty ;</div>

<div style="margin-left:0.5in;margin-right:0in;">rdfs:comment "True if data repository supports Lucene style searching as found in RDF4J, otherwise REGEX will be used to suppoort $search option" ;</div>

<div style="margin-left:0.5in;margin-right:0in;">rdfs:domain odata4sparql:Dataset ;</div>

<div style="margin-left:0.5in;margin-right:0in;">rdfs:isDefinedBy <http://inova8.com/odata4sparql> ;</div>

<div style="margin-left:0.5in;margin-right:0in;">rdfs:label "supports Lucene" ;</div>

<div style="margin-left:0.5in;margin-right:0in;">rdfs:range xsd:boolean ;</div>

<div style="margin-left:0.5in;margin-right:0in;">.</div>


<div style="margin-left:0.5in;margin-right:0in;"></div>

<div style="margin-left:0.5in;margin-right:0in;"></div>

==== {{anchor|Toc489521146}} odata4sparql:deleteBody  ====



The DELETE{}WHERE{} SPARQL text for performing a delete action associated with the OData4SPARQL:Operation.


==== {{anchor|Toc489521147}} odata4sparql:insertBody ====



The INSERT{}WHERE{} SPARQL for performing an insert action with the OData4SPARQL:Operation.


==== {{anchor|Toc489521148}} odata4sparql:updateBody ====



The DELETE{}INSERT{}WHERE{} SPARQL for performing an update action with the OData4SPARQL:Operation.


==== {{anchor|Toc489521149}} odata4sparql:updatePropertyBody ====



The DELETE{}INSERT{}WHERE{} SPARQL for performing an update of a simple property action with the OData4SPARQL:Operation.


= {{anchor|Toc489521150}} How to Use OData2SPARQL =



The OData2SPARQL service obtains its configuration via the following steps:


# Locate a repository of datasets
## On startup OData2SPARQL attempts to locate a remote repository which will contain the definitions of the datasets to be published.
## If no remote repository is located, OData2SPARQL will instead search the local folder within the Tomcat folder: <userdata>\inova8\odata2sparql\<repositoryFolder>\ 
### where <userdata> is 
#### Windows: <user>/Roaming/
#### Linux: /var/opt/ 
### And <repositoryFolder> is as declared defined in Web.xml param repositoryFolder or null if not defined.
## If no local repository is located, OData2SPARQL will use the default files located in this directory including models.ttl to initialize a local repository.
# Query the Queries
## OData2SPARQL will first query the located repository which should contain the OData4sparql ontology for the Models and $metadata Inference queries.
## These queries are associated with an instance of OData4sparql:Metadata within the OData4sparql ontology. Currently there is one instance: OData4sparql:RDFSModel
# Query the datasets
## OData2SPARQL will then use these queries to query the located repository for the dataset definitions using the OData Models Queries defined below.
# OData2SPARQL then uses lazy-loading of the metadata associated with any dataset. 
## When a request is made for a particular dataset, OData2SPARQL checks first to see if the details of that dataset have yet to be loaded.
## If not already loaded, OData2SPARQL will use the OData $metadata Inference Queries below, that were loaded in step 2 above, to infer the model to be published 





Details of the queries that supply these details are in OData4SPARQL:Metadata Queriessection of the Appendix


The steps to setup this configuration are described in the following sections:


# Installation: Install the OData2SPARQL service
# Service Configuration: Configure how the OData2sparql service will map from the underlying RDF triple stores
# Models configuration: Configure the datasets that will be published by the service
# Operation configuration: Configure the operations to be published



== {{anchor|Toc489521151}} Installing the OData2SPARQL service ==



The OData2sparql application is provided as a WAR file which can be installed into any compatible application server, such as TOMCAT. This WAR file has been optimized for Tomcat 8 and above, and requires Java8

== {{anchor|Toc489521152}} Service Configuration ==

The odat2sparql service obtains its configuration directives from the OData4SPARQL file which contains the definition of the OData4SPARQL ontology. 

This ontology describes the supporting information required for the OData2SPARQL service, such as how to define the repositories which will deliver the data and vocabulary. This definition in turn uses the [http://www.openrdf.org/config/sail http://www.openrdf.org/config/sail] ontology.

Additionally this file defines the SPARQL queries that will be used to deduce the OData metadata from the triple store. 

At present there is one set of Metadata queries that assumes the triple store is organized as an RDFS model, RDFSModel. Other sets of metadata model queries can be defined in this file.

== {{anchor|Toc489521153}} Configuration File Locations ==

There are serveral locations within which the service will seek its configuration files:


<div style="margin-left:0.5in;margin-right:0in;">'''<catalina>:''' the webapp location </div>


<div style="margin-left:0.5in;margin-right:0in;">'''<userdata>:''' The userdata folder where configuration files will be stored.</div>

<div style="margin-left:1.5in;margin-right:0in;">Windows: System.getenv("AppData")</div>

<div style="margin-left:1.5in;margin-right:0in;">Linux: /var/opt/</div>

=== {{anchor|Toc489521154}} <catalina>\odata2sparql.v2\WEB-INF\classes\ ===

# '''logback.xml:''' Contains configuration of the desired level of logging. Logs will be written to the default logging location on the server, in the case of Tomact this will be /logs/



=== {{anchor|Toc489521155}} <catalina>\odata2sparql.v2\WEB-INF\classes\ontologies\ ===



This contains copies of the following ontologies which are loaded to allow configuration of the odat2sparql service. These are installed as part of the WAR file but can be view.# '''22-rdf-syntax-ns.ttl:''' A copy of the RDF ontology
# '''odata4sparql.rdf:''' The odata2sparql model containing the queries for extracting the odata metadata from the models specified in models.ttl
# '''odata4sparql.validation.ttl:''' SPIN validation rules to check one’s model.ttl for completeness
# '''rdf-schema.ttl:''' RDFS ontology
# '''sail.rdf:''' The SAIL model that complements the RDF4J RDF mediation
# '''sp.ttl:''' The SPIN vocabulary
# '''virtuoso.rdf:''' A ‘patch’ for Virtuoso so that is recognizes owl:Class as a subClassOf rdfs:Class



=== {{anchor|Toc489521156}} <userdata>\inova8\odata2sparql\<repositoryFolder>\ ===

# '''Models.ttl:''' This contains the model configuration file which specifies which endpoints will be published, where the data will be found, and from where the corresponding metadata should be extracted.





In order to allow multiple concurrent odata2sparql.v4 services running simultaneously, V4 includes in the web.xml a parameter ‘repositoryFolder’ whose default value is V4. If it is required that multiple odata2sparql.v4 services run concurrently, then each web.xml should be modified to reference a different repositoryFolder. Without this the subsequent services will report a lock on the folder’s contents and will fail to start.

=== {{anchor|Toc489521157}} <userdata>\inova8\odata2sparql\<repositoryFolder>\repositories\ ===



This is the preferred location within which odata2sparql will build its persistent configuration model. Note that this will create a subfolder /system within which there maybe another folder called /lock. When the service is running this will contain lock files. When the service is stopped normally these lock files will be removed, allowing the service to restart. However if the service was stopped abnormally, these lock files will remain, preventing the service restarting. Simple remove these lock files, and then attempt to restart.

== {{anchor|Toc489521158}} Models Configuration ==

The service is configured via the models.ttl file. This configuration file uses the oadat4sparql vocabulary, which in turn uses the RDF4J SAIL vocabulary.

=== {{anchor|Toc489521159}} Models Configuration File ===

The Models file contains the configuration details of the SPARQL sources that will be published as OData services. 

The Models file is an RDFS/OWL ontology using the [http://inova8.com/odata4sparql http://inova8.com/OData4sparql] vocabulary. In principle any of the serialization formats for RDF can be used such as RDF/XML, but in practice the Turtle TTL format is much easier to read and edit.

As a RDF/OWL file editors such as Protégé or TopBraidComposer can be used to facilitate editing of this file. However the structure is simple enough to use any text editor.

=== {{anchor|Toc489521160}} Data and Vocabulary Repositories ===

When configuring an OData2sparql service, the configuration requires two repositories to be defined (they can be the same) for each endpoint to be published:* '''Data Repository''': this is the repository that contains all of the data, and will be the repository queried by an OData request. If no Vocabulary repository is defined, then this is also the repository from which the OData $metadata model will be inferred. The inference of the $metadata will search all of the triples for any declared classes and properties to be published. 
* '''Vocabulary Repository''': this is the repository from which the OData $metadata model will be inferred using the queries defined in the OData4sparql.rdf. Since this Vocabulary Repository can be distinct from the data repository, and indeed be hosted in an entirely separate triple store if required. The Vocabulary repository needs to declare the following:
** RDFS/OWL Classes which are mapped to OData entitypes and entitysets.
** RDFS/OWL Data properties which are mapped to OData properties.
** RDFS/OWL Object properties which are mapped to OData navigation properties and association sets.
** SPIN templates which are mapped to OData function imports or operations.



<div style="margin-left:0.5in;margin-right:0in;">Thus it is possible to tailor the model that is published via the OData $metadata by what is defined in the Vocabulary Repository</div>

==== {{anchor|Toc489521161}} OData Service Declaration ====

The first section defines a particular OData service as OData4sparql:Dataset, a subClassOf void:Dataset

As part of this definition, we will need to define how that OData service will get its data and vocabulary. This declaration is done via the OpenRdf concept of a ‘Repository’.

Two repositories are require: a repository that is the source of the data, and (optionally) a repository that is the source of the vocabulary.

<div style="margin-left:0.5in;margin-right:0in;"><nowiki># Declaration of the endpoint http://<base>/sparql/2.0/</nowiki><span style="background-color:#ffff00;"><ODataName></span></div>

<div style="margin-left:0.5in;margin-right:0in;"><nowiki># For example </nowiki><span style="background-color:#ffff00;"><ODataName></span> = NW</div>

<div style="margin-left:0.5in;margin-right:0in;">OData4sparql:<span style="background-color:#ffff00;"><ODataName></span></div>

<div style="margin-left:0.5in;margin-right:0in;">rdf:type OData4sparql:Dataset ;</div>

<div style="margin-left:0.5in;margin-right:0in;">rdf:type OData4sparql:Prefix ;</div>

<div style="margin-left:0.5in;margin-right:0in;"><nowiki># Declaration of the SPARQL source of data </nowiki><span style="background-color:#ffff00;"><Datasource></span></div>

<div style="margin-left:0.5in;margin-right:0in;"><nowiki># For example </nowiki><span style="background-color:#ffff00;"><Datasource></span> = NW_Data</div>

<div style="margin-left:0.5in;margin-right:0in;">OData4sparql:dataRepository :<span style="background-color:#ffff00;"><Datasource></span><nowiki>;</nowiki></div>

<div style="margin-left:0.5in;margin-right:0in;"><nowiki># Declaration of any prefixes that make the OData response more readable </nowiki></div>

<div style="margin-left:0.5in;margin-right:0in;">OData4sparql:datasetPrefix OData4sparql:NW ;</div>

<div style="margin-left:0.5in;margin-right:0in;">OData4sparql:datasetPrefix OData4sparql:OWL ;</div>

<div style="margin-left:0.5in;margin-right:0in;">OData4sparql:datasetPrefix OData4sparql:RDF ;</div>

<div style="margin-left:0.5in;margin-right:0in;">OData4sparql:datasetPrefix OData4sparql:RDFS ;</div>

<div style="margin-left:0.5in;margin-right:0in;">OData4sparql:defaultPrefix OData4sparql:NW ;</div>

<div style="margin-left:0.5in;margin-right:0in;"><nowiki># Declaration of the namespace of the datasource </nowiki><span style="background-color:#ffff00;"><Namespace></span></div>

<div style="margin-left:0.5in;margin-right:0in;"><nowiki># For example </nowiki><span style="background-color:#ffff00;"><Namespace></span> = <http://northwind.com/></div>

<div style="margin-left:0.5in;margin-right:0in;">OData4sparql:namespace <span style="background-color:#ffff00;"><Namespace></span> ;</div>

<div style="margin-left:0.5in;margin-right:0in;">OData4sparql:prefix "<span style="color:#000000;"><u>northwind</u></span>"^^xsd:string ;</div>

<div style="margin-left:0.5in;margin-right:0in;"><nowiki># Declaration of the SPARQL source of vocabulary if not the <Datasource></nowiki></div>

<div style="margin-left:0.5in;margin-right:0in;"><nowiki># For example </nowiki><span style="background-color:#ffff00;"><Vocabulary></span> = NW_Vocabulary</div>

<div style="margin-left:0.5in;margin-right:0in;">OData4sparql:vocabularyRepository :<span style="background-color:#ffff00;"><Vocabulary></span> ;</div>

<div style="margin-left:0.5in;margin-right:0in;"><nowiki># Assign a label for the OData service </nowiki></div>

<div style="margin-left:0.5in;margin-right:0in;">rdfs:label <span style="background-color:#ffff00;"><ODataName_Label></span>^^xsd:string ;</div>

<div style="margin-left:0.5in;margin-right:0in;">.</div>

==== {{anchor|Toc489521162}} dataRepository Declaration ====

Next we should define the implementation details of the dataRepository and the vocabularyRepository. First of all the dataRepository which will be responsible for delivery the results of the OData queries translated to SPARQL. 

This declaration follows the OpenRdf definition of a repository. Currently these repositories are shown as <span style="background-color:#ffffff;color:#222222;">openrdf:SPARQLRepository types of repository implementations, although in principle any of the available OpenRdf repository types could be used.</span>

<div style="margin-left:0.5in;margin-right:0in;">:<span style="background-color:#ffff00;"><Datasource></span></div>

<div style="margin-left:0.5in;margin-right:0in;">rdf:type rep:Repository ;</div>

<div style="margin-left:0.5in;margin-right:0in;">rep:repositoryID "<span style="background-color:#ffff00;"><Datasource></span>"^^xsd:string ;</div>

<div style="margin-left:0.5in;margin-right:0in;"><nowiki># Definition of the implementation of the Repository </nowiki><span style="background-color:#ffff00;"><Datasource_Impl</span>></div>

<div style="margin-left:0.5in;margin-right:0in;"><nowiki># For example </nowiki><span style="background-color:#ffff00;"><Datasource_Impl</span>> = NW_Data_Impl</div>

<div style="margin-left:0.5in;margin-right:0in;">rep:repositoryImpl :<span style="background-color:#ffff00;"><Datasource_Impl></span> ;</div>

<div style="margin-left:0.5in;margin-right:0in;">rdfs:label "<span style="background-color:#ffff00;"><Datasource></span>"^^xsd:string ;</div>

<div style="margin-left:0.5in;margin-right:0in;">.</div>

<div style="margin-left:0.5in;margin-right:0in;">:<span style="background-color:#ffff00;"><Datasource_Impl></span></div>

<div style="margin-left:0.5in;margin-right:0in;">rdf:type openrdf:SPARQLRepository ;</div>

<div style="margin-left:0.5in;margin-right:0in;">OData4sparql:defaultQueryLimit 1000 ;</div>

<div style="margin-left:0.5in;margin-right:0in;">OData4sparql:sparqlProfile OData4sparql:DEFAULT ;</div>

<div style="margin-left:0.5in;margin-right:0in;">rep:repositoryType openrdf:SPARQLRepository ;</div>

<div style="margin-left:0.5in;margin-right:0in;"><nowiki># Define the URLs of the SPARQL endpoints to be used for query and update</nowiki></div>

<div style="margin-left:0.5in;margin-right:0in;"><nowiki># For example </nowiki><span style="background-color:#ffff00;"><data_query_endpoint></span> = <[http://localhost:8890/sparql?format=xml http://localhost:8890/sparql?format=xml]></div>

<div style="margin-left:0.5in;margin-right:0in;"><nowiki># and </nowiki><span style="background-color:#ffff00;"><data_update_endpoint></span> = <[http://localhost:8890/sparql?default-graph-uri=http://northwind.com/ http://localhost:8890/sparql?default-graph-uri=http://northwind.com/]> </div>

<div style="margin-left:0.5in;margin-right:0in;">sparql:query-<span style="color:#000000;"><u>endpoint</u></span> <span style="background-color:#ffff00;"><data_query_endpoint></span> ;</div>

<div style="margin-left:0.5in;margin-right:0in;">sparql:update-<span style="color:#000000;"><u>endpoint</u></span> <span style="background-color:#ffff00;"><data_update_endpoint></span> ;</div>

<div style="margin-left:0.5in;margin-right:0in;">rdfs:label "<span style="background-color:#ffff00;"><Datasource_Impl></span>"^^xsd:string ;</div>

<div style="margin-left:0.5in;margin-right:0in;">.</div>

==== {{anchor|Toc489521163}} vocabularyRepository Declaration ====

Next is the dataRepository which is responsible for delivering the model details so that the OData metadata can be created. This can be the same as the dataRepository. However the way that this service deduces the model, it can be more performant to use a separate endpoint. Note that the service deduces the model by executing a sequence of SPARQL queries defined in the model file OData4sparql against the vocabularyRepository.

<div style="margin-left:0.5in;margin-right:0in;">:<span style="background-color:#ffff00;"><Vocabulary></span></div>

<div style="margin-left:0.5in;margin-right:0in;">rdf:type rep:Repository ;</div>

<div style="margin-left:0.5in;margin-right:0in;">rep:repositoryID "<span style="background-color:#ffff00;"><Vocabulary></span>"^^xsd:string ;</div>

<div style="margin-left:0in;margin-right:0in;"><nowiki># Definition of the implementation of the Repository </nowiki><span style="background-color:#ffff00;"><Vocabulary_Impl</span>></div>

<div style="margin-left:0in;margin-right:0in;"><nowiki># For example </nowiki><span style="background-color:#ffff00;"><Vocabulary_Impl</span>> = NW_Vocabulary_Impl</div>

<div style="margin-left:0.5in;margin-right:0in;">rep:repositoryImpl :<span style="background-color:#ffff00;"> <Vocabulary_Impl></span> ;</div>

<div style="margin-left:0.5in;margin-right:0in;">rdfs:label "<span style="background-color:#ffff00;"><Vocabulary></span>"^^xsd:string ;</div>

<div style="margin-left:0.5in;margin-right:0in;">.</div>

<div style="margin-left:0.5in;margin-right:0in;">:<span style="background-color:#ffff00;"><Vocabulary_Impl></span></div>

<div style="margin-left:0.5in;margin-right:0in;">rdf:type openrdf:SPARQLRepository ;</div>

<div style="margin-left:0.5in;margin-right:0in;">OData4sparql:sparqlProfile OData4sparql:DEFAULT ;</div>

<div style="margin-left:0.5in;margin-right:0in;">rep:repositoryType openrdf:SPARQLRepository ;</div>

<div style="margin-left:0.5in;margin-right:0in;"><nowiki># Define the URLs of the SPARQL endpoints to be used for query and update</nowiki></div>

<div style="margin-left:0.5in;margin-right:0in;"><nowiki># For example </nowiki><span style="background-color:#ffff00;"><vocabulary_query_endpoint></span> = <<http://<span style="color:#000000;"><u>localhost</u></span>:8890/<span style="color:#000000;"><u>sparql</u></span>?default-graph-<span style="color:#000000;"><u>uri</u></span><nowiki>=http://northwind.com/&format=xml&timeout=0></nowiki></div>

<div style="margin-left:0.5in;margin-right:0in;"><nowiki># and </nowiki><span style="background-color:#ffff00;"><vocabulary_update_endpoint></span> = <http://<span style="color:#000000;"><u>localhost</u></span>:8890/<span style="color:#000000;"><u>sparql></u></span></div>

<div style="margin-left:0.5in;margin-right:0in;">sparql:query-<span style="color:#000000;"><u>endpoint</u></span> <span style="background-color:#ffff00;"><vocabulary_query_endpoint></span> ;</div>

<div style="margin-left:0.5in;margin-right:0in;">sparql:update-<span style="color:#000000;"><u>endpoint</u></span> <span style="background-color:#ffff00;"><vocabulary_update_endpoint></span> ;</div>

<div style="margin-left:0.5in;margin-right:0in;">rdfs:label "<span style="background-color:#ffff00;"><Vocabulary_Impl></span>"^^xsd:string ;</div>

<div style="margin-left:0.5in;margin-right:0in;">. </div>

==== {{anchor|Toc489521164}} Endpoint declarations ====



There are some special consideration when defining the endpoint used for vocabulary and data access.

===== Different vocabulary and data endpoint =====

The reason for this is that the vocabulary endpoint, when queried using the metadata queries in OData4sparql.rdf, should respond with the correct classes, properties etc. This in turn depends on the graphs that are imported or available to that endpoint. 

===== Using named-graph-uri URL parameter =====

Some triple stores do not explicitly support owl:imports. Therefore, even though a default-graph is importing the other graphs that are required to define the complete metadata, it might be necessary to add these as ‘using-graph-uri’ parameters.

An example of a triple store that does not support owl:imports is Virtuoso. In the case of Virtuoso the options are as follows:* Option 1: Create a Virtuoso ‘[http://docs.openlinksw.com/virtuoso/rdfgraphsecurity.html graph group’] that contains all of the graphs to satisfy metadata or data queries.
* Option 2: Include all of the graphs necessary to satisfy metadata or data queries as part of the endpoint URL for the corresponding vocabulary or model implementations. For example 





<div style="margin-left:0.5in;margin-right:0in;">[http://localhost:8890/sparql?using-graph-uri=http://northwind.com/&using-graph-uri=http://www.w3.org/2000/01/rdf-schema%23&using-graph-uri=http://www.w3.org/1999/02/22-rdf-syntax-ns%23&using-graph-uri=http://www.w3.org/2004/02/skos/core#&format=xml&timeout=0 http://localhost:8890/sparql?using-graph-uri=http://northwind.com/&using-graph-uri=http://www.w3.org/2000/01/rdf-schema%23&using-graph-uri=http://www.w3.org/1999/02/22-rdf-syntax-ns%23&using-graph-uri=http://www.w3.org/2004/02/skos/core#&format=xml&timeout=0]</div>


It is also important that the graphs referenced are actually available as triples within the triples-store. Access to the namespace is insufficient to resolve the metadata queries.

==== {{anchor|Toc489521165}} Complete Template for New Service ====



A new datasource can be added to models.ttl by following the template below, replacing the highlighted fields with these values:


<div style="margin-left:2.5in;margin-right:0in;"><ODataName> The name for the OData service which will also be used as a prefix throughout. For example NW</div>

<div style="margin-left:2.5in;margin-right:0in;"><ODataNameSpace> The namespace Uri for the data. For example <[http://northwind.com/data/ http://northwind.com/data/]> </div>

<div style="margin-left:2.5in;margin-right:0in;"><ODataName_Data_URI>&nbsp;The URL of SPARQL endpoint to access the data to be delivered by the OData service</div>

<div style="margin-left:2.5in;margin-right:0in;"><ODataName_Vocab_URI>&nbsp;The URL of SPARQL endpoint to access the vocabulary to be delivered by the OData service</div>


<div style="margin-left:0.5in;margin-right:0in;"><span style="color:#222222;">OData4sparql:</span><span style="background-color:#ffff00;"> <ODataName></span></div>

<div style="margin-left:0.5in;margin-right:0in;"><span style="color:#222222;">&nbsp; rdf:type OData4sparql:Dataset ;</span></div>

<div style="margin-left:0.5in;margin-right:0in;"><span style="color:#222222;">&nbsp; rdf:type OData4sparql:Prefix ;</span></div>

<div style="margin-left:0.5in;margin-right:0in;"><span style="color:#222222;">&nbsp; OData4sparql:dataRepository :</span><span style="background-color:#ffff00;"><ODataName></span><span style="color:#222222;">_Data ;</span></div>

<div style="margin-left:0.5in;margin-right:0in;"><span style="color:#222222;">&nbsp; OData4sparql:datasetPrefix OData4sparql:OWL ;</span></div>

<div style="margin-left:0.5in;margin-right:0in;"><span style="color:#222222;">&nbsp; OData4sparql:datasetPrefix OData4sparql:RDF ;</span></div>

<div style="margin-left:0.5in;margin-right:0in;"><span style="color:#222222;">&nbsp; OData4sparql:datasetPrefix OData4sparql:RDFS ;</span></div>

<div style="margin-left:0.5in;margin-right:0in;"><span style="color:#222222;">&nbsp; OData4sparql:defaultPrefix OData4sparql:ENV ;</span></div>

<div style="margin-left:0.5in;margin-right:0in;"><span style="color:#222222;">&nbsp; OData4sparql:namespace</span><span style="color:#222222;">&nbsp;</span><span style="background-color:#ffff00;color:#222222;"><</span><span style="background-color:#ffff00;">ODataNameSpace></span><span style="color:#222222;"><nowiki>;</nowiki></span></div>

<div style="margin-left:0.5in;margin-right:0in;"><span style="color:#222222;">&nbsp; OData4sparql:prefix "</span><span style="background-color:#ffff00;"><ODataName></span><span style="color:#222222;">"^^xsd:string ;</span></div>

<div style="margin-left:0.5in;margin-right:0in;"><span style="color:#222222;">&nbsp; OData4sparql:vocabularyRepository :</span><span style="background-color:#ffff00;"><ODataName></span><span style="color:#222222;">_Vocabulary ;</span></div>

<div style="margin-left:0.5in;margin-right:0in;"><span style="color:#222222;">&nbsp; rdfs:label "</span><span style="background-color:#ffff00;"><ODataName></span><span style="color:#222222;">"^^xsd:string ;</span></div>

<div style="margin-left:0.5in;margin-right:0in;"><span style="color:#222222;">.</span></div>

<div style="margin-left:0.5in;margin-right:0in;"><span style="color:#222222;">:</span><span style="background-color:#ffff00;"><ODataName></span><span style="color:#222222;">_Data</span></div>

<div style="margin-left:0.5in;margin-right:0in;"><span style="color:#222222;">&nbsp; rdf:type rep:Repository ;</span></div>

<div style="margin-left:0.5in;margin-right:0in;"><span style="color:#222222;">&nbsp; rep:repositoryID "</span><span style="background-color:#ffff00;"><ODataName></span><span style="color:#222222;">_Data"^^xsd:string ;</span></div>

<div style="margin-left:0.5in;margin-right:0in;"><span style="color:#222222;">&nbsp; rep:repositoryImpl :</span><span style="background-color:#ffff00;"><ODataName></span><span style="color:#222222;">_Data_Impl ;</span></div>

<div style="margin-left:0.5in;margin-right:0in;"><span style="color:#222222;">&nbsp; rdfs:label "</span><span style="background-color:#ffff00;"><ODataName></span> <span style="color:#222222;">Data"^^xsd:string ;</span></div>

<div style="margin-left:0.5in;margin-right:0in;"><span style="color:#222222;">.</span></div>

<div style="margin-left:0.5in;margin-right:0in;"><span style="color:#222222;">:</span><span style="background-color:#ffff00;"><ODataName></span><span style="color:#222222;">_Data_Impl</span></div>

<div style="margin-left:0.5in;margin-right:0in;"><span style="color:#222222;">&nbsp; rdf:type openrdf:SPARQLRepository ;</span></div>

<div style="margin-left:0.5in;margin-right:0in;"><span style="color:#222222;">&nbsp; OData4sparql:defaultQueryLimit 1000 ;</span></div>

<div style="margin-left:0.5in;margin-right:0in;"><span style="color:#222222;">&nbsp; OData4sparql:sparqlProfile OData4sparql:DEFAULT;</span></div>

<div style="margin-left:0.5in;margin-right:0in;"><span style="color:#222222;">&nbsp; rep:repositoryType openrdf:SPARQLRepository ;</span></div>

<div style="margin-left:0.5in;margin-right:0in;"><span style="color:#222222;">&nbsp; sparql:query-</span><span style="color:#000000;"><u>endpoint</u></span><span style="color:#222222;">&nbsp;</span><span style="background-color:#ffff00;"><ODataName_Data_URI</span><span style="background-color:#ffff00;color:#222222;">></span><span style="color:#222222;">&nbsp;</span><span style="color:#222222;"><nowiki>;</nowiki></span></div>

<div style="margin-left:0.5in;margin-right:0in;"><span style="color:#222222;">&nbsp; sparql:update-</span><span style="color:#000000;"><u>endpoint</u></span><span style="color:#222222;">&nbsp;</span><span style="background-color:#ffff00;"><ODataName_Data_URI</span><span style="background-color:#ffff00;color:#222222;">></span><span style="color:#222222;">&nbsp;</span><span style="color:#222222;"><nowiki>;</nowiki></span></div>

<div style="margin-left:0.5in;margin-right:0in;"><span style="color:#222222;">&nbsp; rdfs:label "</span><span style="background-color:#ffff00;"><ODataName></span> <span style="color:#222222;">Data</span><span style="color:#222222;">&nbsp;</span><span style="color:#000000;"><u>Impl</u></span><span style="color:#222222;">"^^xsd:string ;</span></div>

<div style="margin-left:0.5in;margin-right:0in;"><span style="color:#222222;">.</span></div>

<div style="margin-left:0.5in;margin-right:0in;"><span style="color:#222222;">:</span><span style="background-color:#ffff00;"><ODataName></span><span style="color:#222222;">_Vocabulary</span></div>

<div style="margin-left:0.5in;margin-right:0in;"><span style="color:#222222;">&nbsp; rdf:type rep:Repository ;</span></div>

<div style="margin-left:0.5in;margin-right:0in;"><span style="color:#222222;">&nbsp; rep:repositoryID "</span><span style="background-color:#ffff00;"><ODataName></span><span style="color:#222222;">_Vocabulary"^^xsd:string ;</span></div>

<div style="margin-left:0.5in;margin-right:0in;"><span style="color:#222222;">&nbsp; rep:repositoryImpl :</span><span style="background-color:#ffff00;"><ODataName></span><span style="color:#222222;">Vocabulary_Impl ;</span></div>

<div style="margin-left:0.5in;margin-right:0in;"><span style="color:#222222;">&nbsp; rdfs:label "</span><span style="background-color:#ffff00;"><ODataName></span> <span style="color:#222222;">Vocabulary"^^xsd:string ;</span></div>

<div style="margin-left:0.5in;margin-right:0in;"><span style="color:#222222;">.</span></div>

<div style="margin-left:0.5in;margin-right:0in;"><span style="color:#222222;">:</span><span style="background-color:#ffff00;"><ODataName></span><span style="color:#222222;">_Vocabulary_Impl</span></div>

<div style="margin-left:0.5in;margin-right:0in;"><span style="color:#222222;">&nbsp; rdf:type openrdf:SPARQLRepository ;</span></div>

<div style="margin-left:0.5in;margin-right:0in;"><span style="color:#222222;">&nbsp; OData4sparql:sparqlProfile OData4sparql:DEFAULT;</span></div>

<div style="margin-left:0.5in;margin-right:0in;"><span style="color:#222222;">&nbsp; rep:repositoryType openrdf:SPARQLRepository ;</span></div>

<div style="margin-left:0.5in;margin-right:0in;"><span style="color:#222222;">&nbsp; sparql:query-</span><span style="color:#000000;"><u>endpoint</u></span><span style="color:#222222;">&nbsp;</span><span style="background-color:#ffff00;"><ODataName_Vocab_URI</span><span style="background-color:#ffff00;color:#222222;">></span><span style="color:#222222;">&nbsp;</span><span style="color:#222222;"><nowiki>;</nowiki></span></div>

<div style="margin-left:0.5in;margin-right:0in;"><span style="color:#222222;">&nbsp; sparql:update-</span><span style="color:#000000;"><u>endpoint</u></span><span style="color:#222222;">&nbsp;</span><span style="background-color:#ffff00;"><ODataName_Vocab_URI</span><span style="background-color:#ffff00;color:#222222;">></span><span style="color:#222222;">&nbsp;</span><span style="color:#222222;"><nowiki>;</nowiki></span></div>

<div style="margin-left:0.5in;margin-right:0in;"><span style="color:#222222;">&nbsp; rdfs:label "</span><span style="background-color:#ffff00;"><ODataName></span> <span style="color:#222222;">Vocabulary Impl"^^xsd:string ;</span></div>


=== {{anchor|Toc489521166}} Model Specification Validation ===

# Every dataset to be published must be of type odata4sparql:Dataset.
# Every dataset must have a odata4sparql:dataRepository of type http://www.openrdf.org/config/repository#Repository.
# Every dataset may have a odata4sparql:vocabularyRepository http://www.openrdf.org/config/repository#Repository.
# Every dataRepository and vocabularyRepository must have a repository implementation of a certain type, usually http://www.openrdf.org#SPARQLRepository
# Every repository implementation must have a definition of how to access the triplestore together with any parameters to limit to which graphs the queries will be limited.





These validations are included as spin:constraints in odata4sparql.validation. These can be run in TopBraidComposer via the Eclipse Problems view, with refresh [[Image:Picture 7.png|top]]to reveal any problems as shown below:


[[Image:Picture 21.png|top]]

<div style="text-align:center;">{{anchor|Toc489521241}} '''Figure 17: Validation problems View'''</div>

== {{anchor|Ref485279568}} {{anchor|Toc489521167}} Operations Configuration ==

SPARQL does not include the concept of database views as we find in SQL. However OData allows the declaration of ‘Operations’ that might or might not have side effects on the underlying database. By side-effects we mean that the invocation of the operation could cause the underlying data to change. With OData2sparql we restrict operations to those that have no such side-effects. In other words, the execution of canned database queries.


However OData2SPARQL does allow the association of insert, update, updateproperty, and delete SPARQL actions to be associated with each operation. (see Adding CRUD support to Operations)


The creation of an OData operation is equivalent to creating a pseudo-class within the model. 

<div style="text-align:center;">[[Image:Picture 16.png|top]]</div>

<div style="text-align:center;">{{anchor|Toc489521242}} '''Figure 18: OData Operation as pseudo Semantic Class'''</div>


Just like any other class, we would want instances of this class to be linked to other instances within the model. To do this we need to declare object- and datatype-properties for this pseudo-class. In that way we have a means to navigate from one instance to instances of the pseudo-class, or navigate from an instance of the pseudo-class to linked resources.

=== {{anchor|Toc489521168}} Operation Catalog ===

SPARQL queries can be stored as first class objects using the OData4sparql:Operation. This capability can be used to * Create pseudo OData entitySets that aggregate data
* Create pseudo OData entitySets that transform the underlying semantic model into a different structure, such as hiding reified, but usually blank, objects.



=== {{anchor|Toc489521169}} Operation Configuration Example ===



As an example we might wish to embed the following query into the Northwind model. 


<div style="margin-left:0.5in;margin-right:0in;">select '''?order''' '''?prod '''(sum(?quantity * ( ?price * (1-?discount) )) as '''?value''')</div>

<div style="margin-left:0.5in;margin-right:0in;">where{</div>

<div style="margin-left:1in;margin-right:0in;">?orderdetail a <http://northwind.com/model/OrderDetail> .</div>

<div style="margin-left:1in;margin-right:0in;">?orderdetail <http://northwind.com/model/order> ?order .</div>

<div style="margin-left:1in;margin-right:0in;">?orderdetail <http://northwind.com/model/product> ?prod.</div>

<div style="margin-left:1in;margin-right:0in;">?orderdetail <http://northwind.com/model/quantity> ?quantity .</div>

<div style="margin-left:1in;margin-right:0in;">?orderdetail <http://northwind.com/model/unitPrice> ?price .</div>

<div style="margin-left:1in;margin-right:0in;">?orderdetail <http://northwind.com/model/discount> ?discount </div>

<div style="margin-left:0.5in;margin-right:0in;">} group by ?order ?prod</div>


This SPARQL select query returns the total value of each product within a particular order. Both ‘order’ and ‘product’ would be instances of the existing Order and Product class, and therefore need to be linked via objectProperties to those classes. The ‘value’ would be an additional DatatypeProperty associated with this pseudo-class.


This information is shown diagrammatically below:

<div style="text-align:center;">[[Image:Picture 18.png|top]]</div>

<div style="text-align:center;">{{anchor|Toc489521243}} '''Figure 19: Pseudo-Class with Additional Predicates and Inverses'''</div>


The procedure to declare this OData operation is as follows:


# Create a new graph in the database where the operations can be defined. Note that this is not obligatory, but it does help to separate the definitions of the operations from the remainder of the vocabulary. An example would be 



<div style="margin-left:0.5in;margin-right:0in;">http://northwind.com/operations/</div># Create and test the SPARQL query



<div style="margin-left:1in;margin-right:0in;"></div>

<div style="margin-left:0.25in;margin-right:0in;">select ?order </div>

<div style="margin-left:1in;margin-right:0in;">?prod </div>

<div style="margin-left:1in;margin-right:0in;">(sum(?quantity * ( ?price * (1-?discount) )) as ?value)</div>

<div style="margin-left:0.25in;margin-right:0in;">where{</div>

<div style="margin-left:0.5in;margin-right:0in;">?orderdetail a <http://northwind.com/model/OrderDetail> .</div>

<div style="margin-left:0.5in;margin-right:0in;">?orderdetail <http://northwind.com/model/order> ?order .</div>

<div style="margin-left:0.5in;margin-right:0in;">?orderdetail <http://northwind.com/model/product> ?prod.</div>

<div style="margin-left:0.5in;margin-right:0in;">?orderdetail <http://northwind.com/model/quantity> ?quantity .</div>

<div style="margin-left:0.5in;margin-right:0in;">?orderdetail <http://northwind.com/model/unitPrice> ?price .</div>

<div style="margin-left:0.5in;margin-right:0in;">?orderdetail <http://northwind.com/model/discount> ?discount </div>

<div style="margin-left:0.25in;margin-right:0in;">} group by ?order ?prod</div>


# Create a OData4sparql:Operation within the ‘operations’ ontology:



<div style="margin-left:0.5in;margin-right:0in;"></div>

<div style="margin-left:0.25in;margin-right:0in;">model:OrderSummary</div>

<div style="margin-left:0.5in;margin-right:0in;">rdf:type OData4sparql:Operation .</div>


# For each selected resource in the select list create an objectProperty with the pseudo-class as its domain, and range of the class of the selected resource. Also create its corresponding inverseProperty so one can navigate in both directions:



<div style="margin-left:0.5in;margin-right:0in;"></div>

<div style="margin-left:1in;margin-right:0in;">model:orderSummary_order</div>

<div style="margin-left:1in;margin-right:0in;">rdf:type owl:ObjectProperty ;</div>

<div style="margin-left:1in;margin-right:0in;">rdfs:domain model:OrderSummary ;</div>

<div style="margin-left:1in;margin-right:0in;">rdfs:label "part of Order" ;</div>

<div style="margin-left:1in;margin-right:0in;">rdfs:range model:Order ;</div>

<div style="margin-left:0.5in;margin-right:0in;">.</div>


<div style="margin-left:1in;margin-right:0in;">model:order_orderSummary</div>

<div style="margin-left:1in;margin-right:0in;">rdf:type owl:ObjectProperty ;</div>

<div style="margin-left:1in;margin-right:0in;">rdfs:label "order order summary" ;</div>

<div style="margin-left:1in;margin-right:0in;">owl:inverseOf model:orderSummary_order ;</div>

<div style="margin-left:1in;margin-right:0in;">.</div>


<div style="margin-left:1in;margin-right:0in;">Note: OData2SPARQL will use any objectproperty value as part of the pseudo primary key of the operation entity. OData keys must be literals, so for each navigationProperty created, ODarta2SPARQL will create a corresponding property using the select variable name as the name of the property. Therefore do *not* make the navigationProperty name the same as the SPOARQL selected variable name</div>


# For each data value create a datatypeProperty with the pseudo-class as its domain.





<div style="margin-left:1in;margin-right:0in;">model:orderSummary_Value</div>

<div style="margin-left:1in;margin-right:0in;">rdf:type owl:DatatypeProperty ;</div>

<div style="margin-left:1in;margin-right:0in;">rdfs:domain model:OrderSummary ;</div>

<div style="margin-left:1in;margin-right:0in;">rdfs:label "order value" ;</div>

<div style="margin-left:1in;margin-right:0in;">rdfs:range xsd:float ;</div>

<div style="margin-left:1in;margin-right:0in;">.</div>


# Add the SPARQL query as the spin:body value of rdf:type sp:Select. Note that this uses the SPIN vocabulary for storing the SPARQL select so it is best to use a SPIN enabled editor such as TopBraidComposer.



<div style="text-align:center;">[[Image:Picture 19.png|top]]</div>

<div style="text-align:center;">{{anchor|Toc489521244}} '''Figure 20: Buiding an OData Operation sp:Select'''</div>

<div style="margin-left:0.5in;margin-right:0in;">The text of the SPARQL select can be pasted into the spin:body, at which time TBC will parse the query and identify the sp:resultVariables as a rdf:List. It is important to identify the spl:predicate for each of the variables as shown in the snippet above. </div>


# Ensure that the vocabulary implementation in the models.ttl file has access to this new graph via its query-endpoint as shown below, where 





<div style="margin-left:1in;margin-right:0in;">:NW_Vocabulary_Impl</div>

<div style="margin-left:1in;margin-right:0in;">rdf:type openrdf:SPARQLRepository ;</div>

<div style="margin-left:1in;margin-right:0in;">rep:repositoryType openrdf:SPARQLRepository ;</div>

<div style="margin-left:1in;margin-right:0in;">sparql:query-endpoint <http://localhost:8890/sparql?using-graph-uri=http://northwind.com/&using-graph-uri=http://www.w3.org/2000/01/rdf-schema%23&using-graph-uri=http://www.w3.org/1999/02/22-rdf-syntax-ns%23&using-graph-uri=http://inova8.com/OData4sparql/virtuoso'''&using-graph-uri=http://northwind.com/operations/'''&timeout=0> </div>

<div style="margin-left:1in;margin-right:0in;">.</div>


# The operation will now appear in the OData metadata as follows:
## In service details:
## <span style="color:#000000;"><collection&nbsp;href="OrderSummary"></span>



<div style="margin-left:1in;margin-right:0in;"><span style="color:#000000;"><atom:title>OrderSummary</atom:title></span></div>

<div style="margin-left:1in;margin-right:0in;"><span style="color:#000000;"></collection></span></div>


# 
## In $metadata, note that the key is the combination of the resource variables in the select list.



<div style="margin-left:1in;margin-right:0in;"></div>

<div style="margin-left:0.75in;margin-right:0in;"><span style="color:#000000;"><EntityType&nbsp;Name="OrderSummary"></span></div>

<div style="margin-left:1in;margin-right:0in;"><span style="color:#000000;"><Key></span></div>

<div style="margin-left:1.5in;margin-right:0in;"><span style="color:#000000;"><PropertyRef&nbsp;Name="prod"/></span></div>

<div style="margin-left:1.5in;margin-right:0in;"><span style="color:#000000;"><PropertyRef&nbsp;Name="order"/></span></div>

<div style="margin-left:1in;margin-right:0in;"><span style="color:#000000;"></Key></span></div>

<div style="margin-left:1in;margin-right:0in;"><span style="color:#000000;"><Property&nbsp;</span></div>

<div style="margin-left:1in;margin-right:0in;"><span style="color:#000000;">Name="prod"&nbsp;</span></div>

<div style="margin-left:1in;margin-right:0in;"><span style="color:#000000;">Type="Edm.String"&nbsp;</span></div>

<div style="margin-left:1in;margin-right:0in;"><span style="color:#000000;">Nullable="false"/></span></div>

<div style="margin-left:1in;margin-right:0in;"><span style="color:#000000;"><Property&nbsp;</span></div>

<div style="margin-left:1in;margin-right:0in;"><span style="color:#000000;">Name="orderSummary_Value"&nbsp;</span></div>

<div style="margin-left:1in;margin-right:0in;"><span style="color:#000000;">Type="Edm.Double"&nbsp;</span></div>

<div style="margin-left:1in;margin-right:0in;"><span style="color:#000000;">Nullable="true"/></span></div>

<div style="margin-left:1in;margin-right:0in;"><span style="color:#000000;"><Property&nbsp;</span></div>

<div style="margin-left:1in;margin-right:0in;"><span style="color:#000000;">Name="order"&nbsp;</span></div>

<div style="margin-left:1in;margin-right:0in;"><span style="color:#000000;">Type="Edm.String"&nbsp;</span></div>

<div style="margin-left:1in;margin-right:0in;"><span style="color:#000000;">Nullable="false"/></span></div>

<div style="margin-left:1in;margin-right:0in;"><span style="color:#000000;"><NavigationProperty&nbsp;</span></div>

<div style="margin-left:1in;margin-right:0in;"><span style="color:#000000;">Name="orderSummary_product"&nbsp;</span></div>

<div style="margin-left:1in;margin-right:0in;"><span style="color:#000000;">Relationship="northwind.orderSummary_product"&nbsp;</span></div>

<div style="margin-left:1in;margin-right:0in;"><span style="color:#000000;">FromRole="OrderSummary"&nbsp;</span></div>

<div style="margin-left:1in;margin-right:0in;"><span style="color:#000000;">ToRole="Product"/></span></div>

<div style="margin-left:1in;margin-right:0in;"><span style="color:#000000;"><NavigationProperty&nbsp;</span></div>

<div style="margin-left:1in;margin-right:0in;"><span style="color:#000000;">Name="orderSummary_order"&nbsp;</span></div>

<div style="margin-left:1in;margin-right:0in;"><span style="color:#000000;">Relationship="northwind.orderSummary_order"&nbsp;</span></div>

<div style="margin-left:1in;margin-right:0in;"><span style="color:#000000;">FromRole="OrderSummary"&nbsp;</span></div>

<div style="margin-left:1in;margin-right:0in;"><span style="color:#000000;">ToRole="Order"/></span></div>

<div style="margin-left:0.75in;margin-right:0in;"><span style="color:#000000;"></EntityType></span></div>

=== {{anchor|Toc489521170}} Parameterized Operation Configuration Example ===



Sometimes we might want to embed a query as an OData4sparql:Operation that accepts a parameter. An example would be a search query to which we pass the search string. An example of such a query is as follows:


<div style="margin-left:0.5in;margin-right:0in;">select <span style="color:#000080;">?orderID</span> <span style="color:#000080;">?shippedDate</span> (sum(<span style="color:#000080;">?quantity</span><nowiki>*</nowiki><span style="color:#000080;">?price</span><nowiki>*(1- </nowiki><span style="color:#000080;">?discount</span> )) as <span style="color:#000080;">?subTotal</span>)</div>

<div style="margin-left:0.5in;margin-right:0in;">where{</div>

<div style="margin-left:1in;margin-right:0in;"><span style="color:#000080;">?orderID</span> a <http://northwind.com/model/Order> .</div>

<div style="margin-left:1in;margin-right:0in;"><span style="color:#000080;">?orderID</span> <http://northwind.com/model/shippedDate> <span style="color:#000080;">?shippedDate.</span></div>

<div style="margin-left:1in;margin-right:0in;"><span style="color:#000080;">?orderdetail</span> <http://northwind.com/model/order> <span style="color:#000080;">?orderID</span> .</div>

<div style="margin-left:1in;margin-right:0in;"><span style="color:#000080;">?orderdetail</span> <http://northwind.com/model/quantity> <span style="color:#000080;">?quantity</span> .</div>

<div style="margin-left:1in;margin-right:0in;"><span style="color:#000080;">?orderdetail</span> <http://northwind.com/model/unitPrice> <span style="color:#000080;">?price</span> .</div>

<div style="margin-left:1in;margin-right:0in;"><span style="color:#000080;">?orderdetail</span> <http://northwind.com/model/discount> <span style="color:#000080;">?discount</span> . </div>

<div style="margin-left:1in;margin-right:0in;"><span style="color:#000080;">?orderdetail</span> <http://northwind.com/model/product> <span style="color:#000080;">?prod</span> .</div>

<div style="margin-left:1in;margin-right:0in;"><span style="color:#000080;">?prod</span> rdfs:label <span style="color:#000080;">?prodlabel</span> . </div>

<div style="margin-left:1in;margin-right:0in;"><span style="color:#800080;">'''FILTER'''</span>(regex(<span style="color:#000080;">?prodlabel</span>, <span style="color:#000080;">'''?Summary_of_Sales_by_Years_wildcard'''</span>)) . </div>

<div style="margin-left:0.5in;margin-right:0in;">} </div>

<div style="margin-left:0in;margin-right:0in;">group by <span style="color:#000080;">?orderID</span> <span style="color:#000080;">?shippedDate</span></div>


This SPARQL select query returns the total value of a product within a particular order, where the poduct’s label matches the ?Summary_of_Sales_by_Years_wildcard value via REGEX<span style="color:#000080;">''' '''</span>. 


As before the ?orderID would be instances of the existing Order class, and therefore need to be linked via objectProperties to this class. The ?subTotal and ?shippedDate would be additional datatypeProperties associated with this pseudo-class.


The configuration of this operation proceeds identically to the previous example, however the new variable ?Summary_of_Sales_by_Years_wildcard needs to be treated differently.

===== Supplementary steps for configuring operation parameters =====

# Define predicates for any embedded parameter:



<div style="margin-left:1in;margin-right:0in;">model:Summary_of_Sales_by_Years_wildcard</div>

<div style="margin-left:1in;margin-right:0in;">rdf:type owl:DatatypeProperty ;</div>

<div style="margin-left:1in;margin-right:0in;">rdfs:label "Summary_of_Sales_by_Years_wildcard" ;</div>

<div style="margin-left:1in;margin-right:0in;">rdfs:range xsd:string ;</div>

<div style="margin-left:1in;margin-right:0in;">. </div>

<div style="margin-left:1in;margin-right:0in;">Note that odata2sparql uses the rdfs:label to identify the property, so in the above example Summary_of_Sales_by_Years_wildcard will be used.</div>

<div style="margin-left:1in;margin-right:0in;">Note also there is no need to specify the rdfs:domain of this property.</div># Add the embedded parameter as a spin:constraint on the OData4sparql:Opereation



<div style="margin-left:1in;margin-right:0in;">spin:constraint [</div>

<div style="margin-left:1in;margin-right:0in;">rdf:type spl:Argument ;</div>

<div style="margin-left:1in;margin-right:0in;">spl:predicate model:Summary_of_Sales_by_Years_wildcard ;</div>

<div style="margin-left:1in;margin-right:0in;">spl:valueType xsd:string ;</div>

<div style="margin-left:1in;margin-right:0in;">] ;</div>

<div style="margin-left:0.5in;margin-right:0in;">Note that this uses the SPIN vocabulary for storing the SPARQL select so it is best to use a SPIN enabled editor such as TopBraidComposer.</div>


<div style="text-align:center;">[[Image:Picture 20.png|top]]</div>

<div style="text-align:center;">{{anchor|Toc489521245}} '''Figure 21: Adding Paramter Constraint to Operation'''</div># The operation will now appear in the OData metadata as follows:
## In service details:



<div style="color:#000000;margin-left:1in;margin-right:0in;"></div>

<div style="margin-left:0.5in;margin-right:0in;"><span style="color:#000000;"><collection&nbsp;href="Summary_of_Sales_by_Years"></span></div>

<div style="margin-left:1in;margin-right:0in;"><span style="color:#000000;"><atom:title>Summary_of_Sales_by_Years</atom:title></span></div>

<div style="margin-left:1in;margin-right:0in;"><span style="color:#000000;"></collection></span></div>


# 
## In $metadata, note that the key is the combination of the resource variables in the select list.



<div style="color:#000000;margin-left:1in;margin-right:0in;"></div>

<div style="margin-left:1in;margin-right:0in;"><span style="color:#000000;"><EntityType&nbsp;Name="Summary_of_Sales_by_Years"></span></div>

<div style="margin-left:1in;margin-right:0in;"><span style="color:#000000;"><Key></span></div>

<div style="margin-left:1.5in;margin-right:0in;"><span style="color:#000000;"><PropertyRef&nbsp;Name="orderID"/></span></div>

<div style="margin-left:1in;margin-right:0in;"><span style="color:#000000;"></Key></span></div>

<div style="margin-left:1in;margin-right:0in;"><span style="color:#000000;"><Property&nbsp;</span></div>

<div style="margin-left:1.5in;margin-right:0in;"><span style="color:#000000;">Name="Summary_of_Sales_by_Years_subTotal"&nbsp;</span></div>

<div style="margin-left:1.5in;margin-right:0in;"><span style="color:#000000;">Type="Edm.Double"&nbsp;Nullable="true"/></span></div>

<div style="margin-left:1in;margin-right:0in;"><span style="color:#000000;"><Property&nbsp;</span></div>

<div style="margin-left:1.5in;margin-right:0in;"><span style="color:#000000;">Name="orderID"&nbsp;</span></div>

<div style="margin-left:1.5in;margin-right:0in;"><span style="color:#000000;">Type="Edm.String"&nbsp;</span></div>

<div style="margin-left:1.5in;margin-right:0in;"><span style="color:#000000;">Nullable="false"/></span></div>

<div style="margin-left:1in;margin-right:0in;"><span style="color:#000000;"><Property&nbsp;</span></div>

<div style="margin-left:1.5in;margin-right:0in;"><span style="color:#000000;">Name="Summary_of_Sales_by_Years_shippedDate"&nbsp;</span></div>

<div style="margin-left:1.5in;margin-right:0in;"><span style="color:#000000;">Type="Edm.DateTime"&nbsp;</span></div>

<div style="margin-left:1.5in;margin-right:0in;"><span style="color:#000000;">Nullable="true"/></span></div>

<div style="margin-left:1in;margin-right:0in;"><span style="color:#000000;"><NavigationProperty&nbsp;</span></div>

<div style="margin-left:1.5in;margin-right:0in;"><span style="color:#000000;">Name="Summary_of_Sales_by_Years_Order"&nbsp;</span></div>

<div style="margin-left:1.5in;margin-right:0in;"><span style="color:#000000;">Relationship="northwind.Summary_of_Sales_by_Years_Order"&nbsp;</span></div>

<div style="margin-left:1.5in;margin-right:0in;"><span style="color:#000000;">FromRole="Summary_of_Sales_by_Years"&nbsp;</span></div>

<div style="margin-left:1.5in;margin-right:0in;"><span style="color:#000000;">ToRole="Order"/></span></div>

<div style="margin-left:1in;margin-right:0in;"><span style="color:#000000;"></EntityType></span></div>


# 
## In addition a FunctionImport will appear within the EntityContainer of the $metadata:





<div style="margin-left:1in;margin-right:0in;"><span style="color:#000000;"><FunctionImport&nbsp;</span></div>

<div style="margin-left:1in;margin-right:0in;"><span style="color:#000000;">Name="Summary_of_Sales_by_Years"&nbsp;</span></div>

<div style="margin-left:1in;margin-right:0in;"><span style="color:#000000;">ReturnType="Collection(northwind.Summary_of_Sales_by_Years)"&nbsp;</span></div>

<div style="margin-left:1in;margin-right:0in;"><span style="color:#000000;">EntitySet="Summary_of_Sales_by_Years"&nbsp;</span></div>

<div style="margin-left:1in;margin-right:0in;"><span style="color:#000000;">m:HttpMethod="GET"&nbsp;IsBindable="true"></span></div>

<div style="margin-left:1in;margin-right:0in;"><span style="color:#000000;"><Parameter&nbsp;</span></div>

<div style="margin-left:1.5in;margin-right:0in;"><span style="color:#000000;">Name="Summary_of_Sales_by_Years_wildcard"&nbsp;</span></div>

<div style="margin-left:1.5in;margin-right:0in;"><span style="color:#000000;">Type="Edm.String"&nbsp;Nullable="false"/></span></div>

<div style="margin-left:1in;margin-right:0in;"><span style="color:#000000;"></FunctionImport></span></div>


# This operation can be used within any OData URL as follows, note the assignment of a value to the ?Summary_of_Sales_by_Years_wildcard parameter :



<div style="margin-left:0in;margin-right:0in;"><span style="color:#000000;">../Summary_of_Sales_by_Years()?Summary_of_Sales_by_Years_wildcard='33'</span></div>

=== {{anchor|Ref488124207}} {{anchor|Toc489521171}} Adding CRUD support to Operations ===

OData2SPARQL allows the addition of the following SPARQL actions to an operation:


* odata4sparql:deleteBody: 
** the DELETE{}WHERE{} SPARQL for performing a delete action
** use ##DELETEVALUES template to provide the primary fields of the data to be deleted
* odata4sparql:insertBody: 
** the INSERT{}WHERE{} SPARQL for performing an insert action
** use ##INSERTVALUES template to provide the key fields and attribute values to be inserted
* odata4sparql:updateBody: 
** the DELETE{}INSERT{}WHERE{} SPARQL for performing an update action
** use ##INSERTVALUES template to provide the key fields and attribute values to which they should be updated
** use ##DELETEVALUES template to provide the primary fields of the data to be updated
* odata4sparql:updatePropertyBody: 
** the DELETE{}INSERT{}WHERE{} SPARQL for performing an update of a simple property action
** use DELETEVALUES template to provide the primary fields of the data to be updated
** use ##UPDATEPROPERTYVALUES template to provide the new property, value pair to be updated





Each of the SPARQL bodies can reference the following templates whose purpose is to deliver VALUES values within the SPARQL statements. 


The templates define the names of the variables that will be bound by OData2SPARQL. These should correspond to the variable names declared for the operation. The number of values should match the VALUES() statements otherwise a SPARQL error will result.


* <nowiki>##INSERTVALUES( <list of valuables, eg ?arg> )##</nowiki>
** Contains the new values of a pseudo-entity (operation) that are to be inserted or updated.
** Each ?arg is substituted with the values posted. Otherwise UNDEF is substituted.



<div style="margin-left:1.5in;margin-right:0in;">VALUES(?NEWcustomer ?NEWcustomerCompanyName ?NEWcustomerCity ?NEWorder ?NEWshipCity ){</div>

<div style="margin-left:1.5in;margin-right:0in;"><nowiki>##INSERTVALUES(?customer </nowiki>?customerCompanyName ?customerCity ?order ?shipCity )##</div>

<div style="margin-left:1.5in;margin-right:0in;">}</div>* 
** Becomes



<div style="margin-left:1.5in;margin-right:0in;">VALUES(?NEWcustomer ?NEWcustomerCompanyName ?NEWcustomerCity ?NEWorder ?NEWshipCity {</div>

<div style="margin-left:1.5in;margin-right:0in;">(<http://northwind.com/Customer-BERGS> “new customer name” “new customer city” <http://northwind.com/Order-10280> “new ship city)</div>

<div style="margin-left:1.5in;margin-right:0in;">}</div>* <nowiki>##DELETEVALUES(<list of valuables, eg ?arg>)##</nowiki>
** Contains the primary key fields (at least) of a pseudo-entity (operation) that is to be updated, deleted, or a property deleted.
** Each ?arg, if it is part of the primary key which it will be if it is an object rather than a literal value, is substituted with the values posted. Otherwise UNDEF is substituted.



<div style="margin-left:1.5in;margin-right:0in;">VALUES(?OLDcustomer ?OLDcustomerCompanyName ?OLDcustomerCity ?OLDorder ?OLDshipCity ){</div>

<div style="margin-left:1.5in;margin-right:0in;"><nowiki>##DELETEVALUES(?customer </nowiki>?customerCompanyName ?customerCity ?order ?shipCity )##</div>

<div style="margin-left:1.5in;margin-right:0in;">}</div>* 
** Becomes



<div style="margin-left:1.5in;margin-right:0in;">VALUES(?OLDcustomer ?OLDcustomerCompanyName ?OLDcustomerCity ?OLDorder ?OLDshipCity ){</div>

<div style="margin-left:1.5in;margin-right:0in;">(<http://northwind.com/Customer-BERGS> UNDEF UNDEF <http://northwind.com/Order-10280> UNDEF)</div>* <nowiki>##UPDATEPROPERTYVALUES(?predicate ?value)##</nowiki>
** The predefined arguments ?predicate and ?value are substituted with the predicate and its corresponding value as shown next



<div style="margin-left:1.5in;margin-right:0in;">VALUES(?predicate ?value){</div>

<div style="margin-left:1.5in;margin-right:0in;"><nowiki>##UPDATEPROPERTYVALUES(?predicate </nowiki>?value)##</div>

<div style="margin-left:1.5in;margin-right:0in;">}</div>* 
** Becomes



<div style="margin-left:1.5in;margin-right:0in;">VALUES(?predicate ?value){</div>

<div style="margin-left:1.5in;margin-right:0in;">( model:shipCity "London")</div>

<div style="margin-left:1.5in;margin-right:0in;">}</div>


A detailed example is provided here: Example Updatable Operations

=== {{anchor|Toc489521172}} OData4sparql.Operation Example ===

<span style="color:#000000;">The following</span><span style="color:#000000;">&nbsp;</span>[http://www.w3.org/TR/turtle/ turtle code]<span style="color:#000000;">&nbsp;</span><span style="color:#000000;">exemplifies a complete SPIN query including an executable query template, an optional template argument as well as the base query:</span>


<div style="margin-left:0.5in;margin-right:0in;">:Summary_of_Sales_by_Years</div>

<div style="margin-left:0.5in;margin-right:0in;">aOData4sparql:Operation ;</div>

<div style="margin-left:0.5in;margin-right:0in;">rdfs:label "Summary of Sales by Years"^^xsd:string ;</div>

<div style="margin-left:0.5in;margin-right:0in;">spin:body [ a sp:Select ;</div>

<div style="margin-left:0.5in;margin-right:0in;">sp:groupBy ( [ sp:varName "orderID"^^xsd:string ] [ sp:varName</div>

<div style="margin-left:0.5in;margin-right:0in;">"shippedDate"^^xsd:string ] ) ;</div>

<div style="margin-left:0.5in;margin-right:0in;">sp:resultVariables ( [ sp:varName "orderID"^^xsd:string ;</div>

<div style="margin-left:0.5in;margin-right:0in;">spl:predicate :Summary_of_Sales_by_Years_Order</div>

<div style="margin-left:0.5in;margin-right:0in;">] [ sp:varName "shippedDate"^^xsd:string ;</div>

<div style="margin-left:0.5in;margin-right:0in;">spl:predicate :Summary_of_Sales_by_Years_shippedDate</div>

<div style="margin-left:0.5in;margin-right:0in;">] [ sp:expression [ a sp:Sum ;</div>

<div style="margin-left:0.5in;margin-right:0in;">sp:expression [ a sp:mul ; sp:arg1 [ a sp:mul ; sp:arg1 [ sp:varName "quantity"^^xsd:string ] ; sp:arg2 [ sp:varName "price"^^xsd:string ] ] ; sp:arg2 [ a sp:sub ; sp:arg1 1 ; sp:arg2 [ sp:varName "discount"^^xsd:string ]</div>

]

<div style="margin-left:0.5in;margin-right:0in;">]</div>

<div style="margin-left:0.5in;margin-right:0in;">] ;</div>

<div style="margin-left:0.5in;margin-right:0in;">sp:varName "subTotal"^^xsd:string ;</div>

<div style="margin-left:0.5in;margin-right:0in;">spl:predicate :Summary_of_Sales_by_Years_subTotal</div>

<div style="margin-left:0.5in;margin-right:0in;">] ) ;</div>

<div style="margin-left:0.5in;margin-right:0in;">sp:text "select ?orderID ?shippedDate (sum(?quantity*?price*(1- ?discount )) as ?subTotal)\r\nwhere{\r\n?orderID a <http://northwind.com/model/Order> .\r\n?orderID <http://northwind.com/model/shippedDate> ?shippedDate.\r\n?orderdetail <http://northwind.com/model/order> ?orderID .\r\n?orderdetail <http://northwind.com/model/quantity> ?quantity .\r\n?orderdetail <http://northwind.com/model/unitPrice> ?price .\r\n?orderdetail <http://northwind.com/model/discount> ?discount . \r\n?orderdetail <http://northwind.com/model/product> ?prod .\r\n?prod rdfs:label ?prodlabel . FILTER(regex(?prodlabel, ?Summary_of_Sales_by_Years_wildcard)) . \r\n} \r\ngroup by ?orderID ?shippedDate"^^xsd:string ;</div>

<div style="margin-left:0.5in;margin-right:0in;">spin:constraint [ a spl:Argument ;</div>

<div style="margin-left:0.5in;margin-right:0in;">spl:predicate :Summary_of_Sales_by_Years_wildcard ;</div>

<div style="margin-left:0.5in;margin-right:0in;">spl:valueType xsd:string</div>

<div style="margin-left:0.5in;margin-right:0in;">] ;</div>

<div style="margin-left:0.5in;margin-right:0in;">skos:prefLabel "Summary of Sales by Years"^^xsd:string . </div>

=== {{anchor|Toc489521173}} Operation Specification Validation ===

# Every operation to be published must be of type odata4SPARQL:Operation.
# Every operation must have a spin:body.
# Every operation’s spin:body must have a sp:text of the query.
# The query should avoid qnames, use full URL instead because those prefixes might not be available within the context that the query is run within OData
## If one really must use qnames make sure the prefixes are declared in the models.ttl
# '''DO NOT''' include PREFIX statements within spin:body because the text will be merged within other SPARQL query, and SPARQL does not allow embedded PREFIX statements
# Every spin:body’s sp:resultVariables needs a sp:varName and a spl:predicate defining the datatypeProperty or objectProperty of the variable.
## If you use TopBraidComposer and overwrite the sp:text, then you may lose the definitions of spl:predicate for each variable.





These validations are included as spin:constraints in odata4sparql.validation. These can be run in TopBraidComposer via the Eclipse Problems view, with refresh [[Image:Picture 22.png|top]]to reveal any problems as shown below:


[[Image:Picture 23.png|top]]

<div style="text-align:center;">{{anchor|Toc489521246}} '''Figure 22: Validation problems View'''</div>


== {{anchor|Toc489521174}} Managing the Service ==

=== {{anchor|Toc489521175}} $RESET and $RELOAD ===



When changes are made to the models.ttl configuration, or the source vocabularies, the OData2sparql service can be restarted to force a full refresh. This forces a reload of the models.ttl file, and also a refresh of the metadata loaded from the dataset vocabularies.


Alternatively the $RESET[/{dataset}] will reset the defined dataset and force a refresh from the dataset vocabularies without restarting the service


Additionally $RELOAD will clear all loaded metadata and reload the models.ttl file.

=== {{anchor|Toc489521176}} Logging ===



OData2SPARQL logs its activity to the application server’s (TOMCAT) logs folder to a file called OData2sparql.log. This log automatically rolls over to a date stamped version OData2sparql<date>.log.


The contents of the Logfile are controlled by the logback.xml found in the applications …/WEB-INF/classes folder. The root-level logging is set by default to “INFO”.


= {{anchor|Toc489521177}} Known Issues =

== {{anchor|Toc489521178}} RDF to OData Metadata-mapping Issues ==



There can be situations where there is not perfect alignment between an ontology and the mapping to OData metadata. OData2SPARQL attempts to mitigate these issues as follows:

=== {{anchor|Toc489521179}} Properties with multiple domains ===



RDF independently describes properties from the classes, and then associates those properties to classes with either domain/range or restrictions. This means that the same property can be associated with more than one class. For example, drawn from the Northwind model

<div style="margin-left:0.5in;margin-right:0in;">:Employee1 :orders :Order35</div>

<div style="margin-left:0.5in;margin-right:0in;">:Customer1 :orders :Order35 </div>

In each case the meaning of :orders is different. In the first example the meaning is that :Employee1 is responsible for orders including :Order35. In the second example the meaning is that :Cusomer1 has placed an order :Order35. From this description it is clear that the modeling is incorrect… we should use different predicates. However this is allowed in RDFS.

This problem will manifest itself if we wish to navigate from an order, say :Order35, to the customer who made the order. The navigation property will map to :orders, in which case we will retrieve both :Employee1 and :Customer1. We need more information to deduce that :Employee1 is not in fact the customer who ordered :Order35. One way would be to ensure that each potential customer is actually of type :Customer. However many would argue that asserting the class of each customer is taking away some of the advantages of the semantic data model: infer such information rather than asserting the fact.

If such inferencing is automatically taking place within the triple store being exposed by the SPARQL endpoint, then the OData2SPARQL query could be modified to include a check that the potential customer is indeed a :Customer. 

However in OData2SPARQL a more pragmatic approach has been taken: it is assumed that good semantic modeling would imply that such ambiguities do not occur!

=== {{anchor|Toc489521180}} Classes with multiple super-classes ===

As of V4, OData only supports single inheritance via the BaseType attribute of an EntityType.

=== {{anchor|Toc489521181}} Incomplete Reasoning leading to incomplete results ===

IDEs such as Protégé and TopBraidComposer will display, for example, instances as a hierarchy of things that are subclassesOf owl:Thing. However these subClassOf relationships are often inferred and not asserted in the supplied data. This can lead to unexpected results such as:* …/owl_Thing() returns no records
* …/skos_Concept() returns many records, especially when SKOS is included in the vocabulary.



This arises because OData2sparql will satisfy the …/owl_Thing() query by finding instances of owl:Thing and any instances of subClassOf owl:Thing. However if the subclasses have not been asserted then OData2sparql will return no results because no subclasses have been asserted.

The solution is to ensure that either inferencing is enabled on the triplestore, or such vocabulary relationships are asserted rather than relying on inferencing.

For example the following graphs could be included in the using-graph-uri:* http://www.w3.org/1999/02/22-rdf-syntax-ns#
* http://www.w3.org/2000/01/rdf-schema#
* http://www.w3.org/2002/07/owl#
* http://www.w3.org/2004/02/skos/core#
** Note that subClassOf not explicitly defined. However the TopBraidComposer version does include these additional triples.
* http://inova8.com/OData4sparql/virtuoso
** Adds some additional subClassOf statements





== {{anchor|Toc489521182}} Usage within Application Issues ==



Different applications use, or in some cases do not use, different features of the OData protocol

=== {{anchor|Toc489521183}} Spotfire ===

==== {{anchor|Toc489521184}} Spotfire OData query ‘builder’ does not support navigation property navigation ====

Applications such as Excel PowerQuery recognize navigation properties (aka ObjectPropeties in OWL-speak) and allow a query to be constructed by navigating from one entity to another entity or entity collection via such navigation properties.


'''''Workaround''''': Spotfire does not, yet, support such query construction. Therefore if one wants to query within Spotfire from more than one entity, the current workaround is to create a SPIN query and publish as an operation. See Operations Configuration. Once configured Spotfire will allow one to query from the query, thus behaving just like a SQL view

=== {{anchor|Toc489521185}} SAP WebIDE ===

==== {{anchor|Toc489521186}} OData2SPARQL does not support an entity request within a batch ====

An issue with the Olingo2 Java library (https://olingo.apache.org/) causes an error to be thrown when a request for a single entity is included within a batched request, and the key is not encoded. An example of such a request would be:


<div style="margin-left:0.5in;margin-right:0in;">Category('NWD:Category-3')</div>


This occurs because a library class (BatchTransformatorCommon) uses [eclipse-javadoc:%E2%98%82=odata2sparql.v2/C:%5C/Program%20Files%5C/Java%5C/jdk1.8.0_05%5C/jre%5C/lib%5C/rt.jar%3Cjava java].[eclipse-javadoc:%E2%98%82=odata2sparql.v2/C:%5C/Program%20Files%5C/Java%5C/jdk1.8.0_05%5C/jre%5C/lib%5C/rt.jar%3Cjava.net net].[eclipse-javadoc:%E2%98%82=odata2sparql.v2/C:%5C/Program%20Files%5C/Java%5C/jdk1.8.0_05%5C/jre%5C/lib%5C/rt.jar%3Cjava.net(URI.class%E2%98%83URI URI].URI([eclipse-javadoc:%E2%98%82=odata2sparql.v2/C:%5C/Program%20Files%5C/Java%5C/jdk1.8.0_05%5C/jre%5C/lib%5C/rt.jar%3Cjava.net(URI.class%E2%98%83URI~URI~Ljava.lang.String;%E2%98%82java.lang.String String] str) to validate the URI. This will fail.


'''''Workaround 1: '''''Specify that the model should not use batch. If one is using a template to create the application this can be done by adding the value useBatch in the manifest as follows:


"models": {

…

"": {

"dataSource": "mainService",

"settings": {

"metadataUrlParams": {

"sap-documentation": "heading"

},

"defaultBindingMode": "TwoWay'''",'''

'''"useBatch" : false'''

}

}

}


'''''Workaround 2: '''''Ensure that the key is encoded in a batch request. For example:


var encodedkey = key.toString().replace(":","%3A")


'''''Workaround 3: '''''Use mapping of ‘~’ in qname rather than ‘:’


Rather than map a URI to a traditional qname such as 


<div style="margin-left:0.5in;margin-right:0in;">Category('NWD:Category-3')</div>


In V4 we have the option to map to 


<div style="margin-left:0.5in;margin-right:0in;">Category('NWD~Category-3')</div>


The advantage of using ‘~’ is that it is a ‘mark’ that has no predefined meaning in a URI whilst ‘:’ does.

==== {{anchor|Toc489521187}} SAPUI5 does not fully support classes derived from a BaseType ====

OData allows an EntityType to be derived from another EntityType by defining the BaseType from which it is derived. In the case of OData2SPARQL all classes are derived from Resource.

However this means that when SAPUI5 looks within the metadata for an EntityType’s key fields it will find none defined except for Resource and any SPIN queries defined as Operations. 

'''''Workaround: '''''Replace use of model.createKey with explicit definition of the key. For example in Detail.controller.js created when using a CRUDMasterDetail template, replace

var sObjectPath = this.getModel().createKey("isCategoryOf", oParameter);

with

var sObjectPath = "Category('" +oParameter.subjectId.toString().replace(":","%3A") + "')";

'''''Workaround: '''''Use the option odata4sparql:useBaseType to ‘flatten’ the hierarchy. This will cause all EntityTypes to have their own key fields, and inherit their superclass dataproperties. However the navigation properties cannot be inherited because they must be unique for the whole schema.

=== Excel PowerQuery ===



Early versions of PowerQuery do not support edm:Date

Earlier versions of PowerQuery will throw an error if the published $metadata contains an EDM:date type of property. This occurs when the ontology uses the xsd:date range for a property.

It is known that PowerQuery Version: 2.26.4128.242 exhibits this problem, whilst Version: 2.48.4792.941 has resolved the problem.

'''''Workaround 1: '''''Upgrade to latest PowerQuery

'''''Workaround 2''''': Replace in the model range xsd:date with xsd:dateTime which maps to an EDM:DateTimeOffset OData type.

= {{anchor|Toc489521188}} Glossary =

The following is a catalog of the working terms and their associated definitions. These terms will probably change in the final version:





{| style="border-spacing:0;width:6.9931in;"
|-
| style="background-color:#7598d9;border-top:0.5pt solid #7598d9;border-bottom:none;border-left:0.5pt solid #7598d9;border-right:none;padding-top:0in;padding-bottom:0in;padding-left:0.0785in;padding-right:0.075in;color:#ffffff;" | '''Term'''
| style="background-color:#7598d9;border-top:0.5pt solid #7598d9;border-bottom:none;border-left:none;border-right:none;padding-top:0in;padding-bottom:0in;padding-left:0.0785in;padding-right:0.075in;color:#ffffff;" | '''Description'''
| style="background-color:#7598d9;border-top:0.5pt solid #7598d9;border-bottom:none;border-left:none;border-right:0.5pt solid #7598d9;padding-top:0in;padding-bottom:0in;padding-left:0.0785in;padding-right:0.075in;color:#ffffff;" | '''References'''
|-
| style="background-color:#ffffff;border-top:0.5pt solid #7598d9;border-bottom:0.5pt solid #7598d9;border-left:0.5pt solid #7598d9;border-right:none;padding-top:0in;padding-bottom:0in;padding-left:0.0785in;padding-right:0.075in;" | '''OBDA Ontology Based Data Access'''
| style="border-top:0.5pt solid #7598d9;border-bottom:0.5pt solid #7598d9;border-left:none;border-right:none;padding-top:0in;padding-bottom:0in;padding-left:0.0785in;padding-right:0.075in;" | 
| style="border-top:0.5pt solid #7598d9;border-bottom:0.5pt solid #7598d9;border-left:none;border-right:0.5pt solid #7598d9;padding-top:0in;padding-bottom:0in;padding-left:0.0785in;padding-right:0.075in;" | 
|-
| style="background-color:#ffffff;border-top:none;border-bottom:none;border-left:0.5pt solid #7598d9;border-right:none;padding-top:0in;padding-bottom:0in;padding-left:0.0785in;padding-right:0.075in;" | '''Mediator'''
| style="border:none;padding-top:0in;padding-bottom:0in;padding-left:0.0785in;padding-right:0.075in;" | 
| style="border-top:none;border-bottom:none;border-left:none;border-right:0.5pt solid #7598d9;padding-top:0in;padding-bottom:0in;padding-left:0.0785in;padding-right:0.075in;" | 
|-
| style="background-color:#ffffff;border-top:0.5pt solid #7598d9;border-bottom:0.5pt solid #7598d9;border-left:0.5pt solid #7598d9;border-right:none;padding-top:0in;padding-bottom:0in;padding-left:0.0785in;padding-right:0.075in;" | '''OWL QL'''
| style="border-top:0.5pt solid #7598d9;border-bottom:0.5pt solid #7598d9;border-left:none;border-right:none;padding-top:0in;padding-bottom:0in;padding-left:0.0785in;padding-right:0.075in;" | 
| style="border-top:0.5pt solid #7598d9;border-bottom:0.5pt solid #7598d9;border-left:none;border-right:0.5pt solid #7598d9;padding-top:0in;padding-bottom:0in;padding-left:0.0785in;padding-right:0.075in;" | 
|-
| style="background-color:#ffffff;border-top:none;border-bottom:none;border-left:0.5pt solid #7598d9;border-right:none;padding-top:0in;padding-bottom:0in;padding-left:0.0785in;padding-right:0.075in;" | '''Rewriting'''
| style="border:none;padding-top:0in;padding-bottom:0in;padding-left:0.0785in;padding-right:0.075in;" | 
| style="border-top:none;border-bottom:none;border-left:none;border-right:0.5pt solid #7598d9;padding-top:0in;padding-bottom:0in;padding-left:0.0785in;padding-right:0.075in;" | 
|-
| style="background-color:#ffffff;border-top:0.5pt solid #7598d9;border-bottom:0.5pt solid #7598d9;border-left:0.5pt solid #7598d9;border-right:none;padding-top:0in;padding-bottom:0in;padding-left:0.0785in;padding-right:0.075in;" | '''Entity Alignment'''
| style="border-top:0.5pt solid #7598d9;border-bottom:0.5pt solid #7598d9;border-left:none;border-right:none;padding-top:0in;padding-bottom:0in;padding-left:0.0785in;padding-right:0.075in;" | Aligning entities, usually using predicates such as owl:sameAs to show two or more differently identifies entities are in fact the same.
| style="border-top:0.5pt solid #7598d9;border-bottom:0.5pt solid #7598d9;border-left:none;border-right:0.5pt solid #7598d9;padding-top:0in;padding-bottom:0in;padding-left:0.0785in;padding-right:0.075in;" | 
|-
| style="background-color:#ffffff;border-top:none;border-bottom:none;border-left:0.5pt solid #7598d9;border-right:none;padding-top:0in;padding-bottom:0in;padding-left:0.0785in;padding-right:0.075in;" | '''Conjunctive Query'''
| style="border:none;padding-top:0in;padding-bottom:0in;padding-left:0.0785in;padding-right:0.075in;" | 
| style="border-top:none;border-bottom:none;border-left:none;border-right:0.5pt solid #7598d9;padding-top:0in;padding-bottom:0in;padding-left:0.0785in;padding-right:0.075in;" | 
|-
| style="background-color:#ffffff;border-top:0.5pt solid #7598d9;border-bottom:0.5pt solid #7598d9;border-left:0.5pt solid #7598d9;border-right:none;padding-top:0in;padding-bottom:0in;padding-left:0.0785in;padding-right:0.075in;" | '''Provenance'''
| style="border-top:0.5pt solid #7598d9;border-bottom:0.5pt solid #7598d9;border-left:none;border-right:none;padding-top:0in;padding-bottom:0in;padding-left:0.0785in;padding-right:0.075in;" | 
| style="border-top:0.5pt solid #7598d9;border-bottom:0.5pt solid #7598d9;border-left:none;border-right:0.5pt solid #7598d9;padding-top:0in;padding-bottom:0in;padding-left:0.0785in;padding-right:0.075in;" | 
|-
| style="background-color:#ffffff;border-top:none;border-bottom:none;border-left:0.5pt solid #7598d9;border-right:none;padding-top:0in;padding-bottom:0in;padding-left:0.0785in;padding-right:0.075in;" | '''Service Bus'''
| style="border:none;padding-top:0in;padding-bottom:0in;padding-left:0.0785in;padding-right:0.075in;" | Service enablement for providers and consumers of services
| style="border-top:none;border-bottom:none;border-left:none;border-right:0.5pt solid #7598d9;padding-top:0in;padding-bottom:0in;padding-left:0.0785in;padding-right:0.075in;" | 
|-
| style="background-color:#ffffff;border-top:0.5pt solid #7598d9;border-bottom:0.5pt solid #7598d9;border-left:0.5pt solid #7598d9;border-right:none;padding-top:0in;padding-bottom:0in;padding-left:0.0785in;padding-right:0.075in;" | '''Messaging'''
| style="border-top:0.5pt solid #7598d9;border-bottom:0.5pt solid #7598d9;border-left:none;border-right:none;padding-top:0in;padding-bottom:0in;padding-left:0.0785in;padding-right:0.075in;" | Event based communications between components (often distributed)
| style="border-top:0.5pt solid #7598d9;border-bottom:0.5pt solid #7598d9;border-left:none;border-right:0.5pt solid #7598d9;padding-top:0in;padding-bottom:0in;padding-left:0.0785in;padding-right:0.075in;" | 
|-
| style="background-color:#ffffff;border-top:none;border-bottom:none;border-left:0.5pt solid #7598d9;border-right:none;padding-top:0in;padding-bottom:0in;padding-left:0.0785in;padding-right:0.075in;" | '''Service registry'''
| style="border:none;padding-top:0in;padding-bottom:0in;padding-left:0.0785in;padding-right:0.075in;" | Repository for the publication and discovery of services
| style="border-top:none;border-bottom:none;border-left:none;border-right:0.5pt solid #7598d9;padding-top:0in;padding-bottom:0in;padding-left:0.0785in;padding-right:0.075in;" | 
|-
| style="background-color:#ffffff;border-top:0.5pt solid #7598d9;border-bottom:0.5pt solid #7598d9;border-left:0.5pt solid #7598d9;border-right:none;padding-top:0in;padding-bottom:0in;padding-left:0.0785in;padding-right:0.075in;" | '''Security infrastructure'''
| style="border-top:0.5pt solid #7598d9;border-bottom:0.5pt solid #7598d9;border-left:none;border-right:none;padding-top:0in;padding-bottom:0in;padding-left:0.0785in;padding-right:0.075in;" | Service authorization and authentication management
| style="border-top:0.5pt solid #7598d9;border-bottom:0.5pt solid #7598d9;border-left:none;border-right:0.5pt solid #7598d9;padding-top:0in;padding-bottom:0in;padding-left:0.0785in;padding-right:0.075in;" | 
|-
| style="background-color:#ffffff;border-top:none;border-bottom:none;border-left:0.5pt solid #7598d9;border-right:none;padding-top:0in;padding-bottom:0in;padding-left:0.0785in;padding-right:0.075in;" | '''Governance'''
| style="border:none;padding-top:0in;padding-bottom:0in;padding-left:0.0785in;padding-right:0.075in;" | Lifecycle management control and consistency
| style="border-top:none;border-bottom:none;border-left:none;border-right:0.5pt solid #7598d9;padding-top:0in;padding-bottom:0in;padding-left:0.0785in;padding-right:0.075in;" | 
|-
| style="background-color:#ffffff;border-top:0.5pt solid #7598d9;border-bottom:0.5pt solid #7598d9;border-left:0.5pt solid #7598d9;border-right:none;padding-top:0in;padding-bottom:0in;padding-left:0.0785in;padding-right:0.075in;" | 
| style="border-top:0.5pt solid #7598d9;border-bottom:0.5pt solid #7598d9;border-left:none;border-right:none;padding-top:0in;padding-bottom:0in;padding-left:0.0785in;padding-right:0.075in;" | 
| style="border-top:0.5pt solid #7598d9;border-bottom:0.5pt solid #7598d9;border-left:none;border-right:0.5pt solid #7598d9;padding-top:0in;padding-bottom:0in;padding-left:0.0785in;padding-right:0.075in;" | 
|-
| style="background-color:#ffffff;border-top:none;border-bottom:none;border-left:0.5pt solid #7598d9;border-right:none;padding-top:0in;padding-bottom:0in;padding-left:0.0785in;padding-right:0.075in;" | 
| style="border:none;padding-top:0in;padding-bottom:0in;padding-left:0.0785in;padding-right:0.075in;" | 
| style="border-top:none;border-bottom:none;border-left:none;border-right:0.5pt solid #7598d9;padding-top:0in;padding-bottom:0in;padding-left:0.0785in;padding-right:0.075in;" | 
|-
| style="background-color:#ffffff;border-top:0.5pt solid #7598d9;border-bottom:0.5pt solid #7598d9;border-left:0.5pt solid #7598d9;border-right:none;padding-top:0in;padding-bottom:0in;padding-left:0.0785in;padding-right:0.075in;" | 
| style="border-top:0.5pt solid #7598d9;border-bottom:0.5pt solid #7598d9;border-left:none;border-right:none;padding-top:0in;padding-bottom:0in;padding-left:0.0785in;padding-right:0.075in;" | 
| style="border-top:0.5pt solid #7598d9;border-bottom:0.5pt solid #7598d9;border-left:none;border-right:0.5pt solid #7598d9;padding-top:0in;padding-bottom:0in;padding-left:0.0785in;padding-right:0.075in;" | 
|-
|}




= {{anchor|Toc489521189}} Bibliography =

<div style="margin-left:0.5in;margin-right:0in;">''D2RQ: Accessing Relational Databases as Virtual RDF Graphs ''. (n.d.). Retrieved from D2RQ: http://d2rq.org/</div>

<div style="margin-left:0.5in;margin-right:0in;">''Introduction to Microsoft Power Query for Excel''. (2014). Retrieved from http://office.microsoft.com/: http://office.microsoft.com/en-us/excel-help/introduction-to-microsoft-power-query-for-excel-HA104003940.aspx</div>

<div style="margin-left:0.5in;margin-right:0in;">Kal&nbsp;Ahmed, G. (2013, April 23-24). ''SPARQL&nbsp;/ OData&nbsp;Interop''. Retrieved from W3C: http://www.w3.org/2013/04/odw/odw13_submission_4.pdf</div>

<div style="margin-left:0.5in;margin-right:0in;">Lawrence, P. (2012, May 13 ). ''Data cathedrals versus information bazaars?'' Retrieved from Inova8: http://inova8.com/joomla/index.php/blog/data-cathedrals-versus-information-bazaars</div>

<div style="margin-left:0.5in;margin-right:0in;">''Linked Data''. (n.d.). Retrieved from http://linkeddata.org/home</div>

<div style="margin-left:0.5in;margin-right:0in;">''LINQPad''. (n.d.). Retrieved from http://www.linqpad.net/: http://www.linqpad.net/</div>

<div style="margin-left:0.5in;margin-right:0in;">Makris, K., Gioldasis, N., Bikakis, N., & Christodoulakis, S. (March 26-30, 2012). SPARQL-RW: transparent query access over mapped RDF data sources. ''Proceedings of the 15th International Conference on Extending Database Technology'', (pp. 610-613 ). Berlin, Germany.</div>

<div style="margin-left:0.5in;margin-right:0in;">Manu Sporny, D. L. (2014, January 16). ''JSON-LD 1.0''. Retrieved from W3C: http://www.w3.org/TR/json-ld/</div>

<div style="margin-left:0.5in;margin-right:0in;">Markus Stocker, A. S. (2008.). ''SPARQL basic graph pattern optimization using selectivity estimation.'' ACM,.</div>

<div style="margin-left:0.5in;margin-right:0in;">''Northwind database''. (2011, Aug 12). Retrieved from Northwind database: http://northwinddatabase.codeplex.com/</div>

<div style="margin-left:0.5in;margin-right:0in;">''OASIS Approves OData 4.0 Standards for an Open, Programmable Web''. (2014, March 17). Retrieved from OASIS: https://www.oasis-open.org/news/pr/oasis-approves-odata-4-0-standards-for-an-open-programmable-web</div>

<div style="margin-left:0.5in;margin-right:0in;">''OData Version 4.0 Part 3: Common Schema Definition Language (CSDL)''. (2014, February 24). Retrieved from OASIS: http://docs.oasis-open.org/odata/odata/v4.0/odata-v4.0-part3-csdl.html</div>

<div style="margin-left:0.5in;margin-right:0in;">''Odata.org''. (n.d.). Retrieved from Odata.org: http://www.odata.org</div>

<div style="margin-left:0.5in;margin-right:0in;">''-ontop- is a platform to query databases as Virtual RDF Graphs using SPARQ''. (n.d.). Retrieved from Ontop: http://ontop.inf.unibz.it/</div>

<div style="margin-left:0.5in;margin-right:0in;">''OpenUI5''. (n.d.). Retrieved from OpenUI5: http://sap.github.io/openui5/</div>

<div style="margin-left:0.5in;margin-right:0in;">''PragmatiQa''. (n.d.). Retrieved from PragmatiQa: http://pragmatiqa.com/</div>

<div style="margin-left:0.5in;margin-right:0in;">''UI Development Toolkit for HTML5 Developer Center ''. (n.d.). Retrieved from http://scn.sap.com/community/developer-center/front-end </div>





= {{anchor|Ref467915359}} {{anchor|Toc489521190}} Appendix =

== {{anchor|Ref467915344}} {{anchor|Toc489521191}} OData4SPARQL:Metadata Queries ==

The queries required by the OData2sparql service are defined in the OData4sparql vocabulary as properties of an OData4SPARQL:Metadata instance. 

Note that the default instance is OData2sparql:RDFSModel

=== {{anchor|Toc489521192}} OData Models Queries ===

The following queries are used to analyze the models.ttl ontology, which is used to define which datasets are to be published:

==== {{anchor|Toc489521193}} http://inova8.com/OData4sparql#prefixQuery ====



Determines the list of prefixes and corresponding namespaces to be used in the endpoint


* <span style="color:#000080;">?prefix: the prefix</span> 
* <span style="color:#000080;">?namespace: the corresponding namespace</span>



==== {{anchor|Toc489521194}} http://inova8.com/OData4sparql#repositoryQuery ====



Returns the details of each and every repository published in the models.ttl file:


* <span style="color:#000080;">?Dataset: The URI of the dataset</span> 
* <span style="color:#000080;">?DatasetName</span>: the name assigned to the dataset
* <span style="color:#000080;">?defaultNamespace: the default namespace of the dataset</span> 
* <span style="color:#000080;">?defaultPrefix: the default prefix </span>
* <span style="color:#000080;">?DataRepositoryID: the identifier of the data repository to be used to resolve data queries</span> 
* <span style="color:#000080;">?DataRepositoryImplType: the SAIL type of implementation (usually SPARQLEndpoint)</span> 
* <span style="color:#000080;">?DataRepositoryImplQueryEndpoint: the endpoint </span>URL, including any graphs names etc, to be used for querying from the dataset
* <span style="color:#000080;">?DataRepositoryImplUpdateEndpoint: the endpoint </span>URL, including any graphs names etc, to be used when updating the dataset

* <span style="color:#000080;">?DataRepositoryImplProfile: the profile of the datasource, used to modify some characteristics of the generated SPARQL queries. One of the following, DEFSAULT used if not specified :</span>
** OData4sparql:ALLEGROGRAPHALLEGROGRAPH
** OData4sparql:DEFAULTDEFAULT
** OData4sparql:JENAJENA
** OData4sparql:SPARQL10SPARQL10
** OData4sparql:SPARQL11SPARQL11
** OData4sparql:TOPQUADRANTTOPQUADRANT
** OData4sparql:VIRTUOSOVIRTUOSO 
* <span style="color:#000080;">?DataRepositoryImplQueryLimit: default query limit</span> 

* <span style="color:#000080;">?VocabularyRepositoryID: the identifier of the vocabulary repository to be used to resolve data queries</span> 
* <span style="color:#000080;">?VocabularyRepositoryImplType: the SAIL type of implementation (usually SPARQLEndpoint)</span> 
* <span style="color:#000080;">?VocabularyRepositoryImplQueryEndpoint: the endpoint </span>URL, including any graphs names etc, to be used for querying from the dataset
* <span style="color:#000080;">?VocabularyRepositoryImplUpdateEndpoint: the endpoint </span>URL, including any graphs names etc, to be used when updating the dataset

* <span style="color:#000080;">?VocabularyRepositoryImplProfile: the profile of the datasource, used to modify some characteristics of the generated SPARQL queries. One of the following, DEFSAULT used if not specified :</span>
** OData4sparql:ALLEGROGRAPHALLEGROGRAPH
** OData4sparql:DEFAULTDEFAULT
** OData4sparql:JENAJENA
** OData4sparql:SPARQL10SPARQL10
** OData4sparql:SPARQL11SPARQL11
** OData4sparql:TOPQUADRANTTOPQUADRANT
** OData4sparql:VIRTUOSOVIRTUOSO 
* <span style="color:#000080;">?VocabularyRepositoryImplQueryLimit: default query limit</span> 
* <span style="color:#000080;">?withRdfAnnotations: true if the OData metadata to be annotated with the RDF/RDFS/OWL descriptions</span> 
* <span style="color:#000080;">?withSapAnnotations: true if the OData metadata to be annotated with the SAP descriptions</span>



<div style="color:#000080;"></div>

==== {{anchor|Toc489521195}} http://inova8.com/OData4sparql#datasetQuery (deprecated) ====



A query used to return the dataset definitions form the models.ttl file


* <span style="color:#000080;">?dataset: the id of the dataset</span> 
* <span style="color:#000080;">?datasourceSparqlEndpoint</span> : the SPARQL endpoint including any additional parameters to define graphs to be used
* <span style="color:#000080;">?datasourceRepository: </span>
* <span style="color:#000080;">?datasourceURL</span> 
* <span style="color:#000080;">?datasourceProfileName: the profile of the datasource, used to modify some characteristics of the generated SPARQL queries. One of the following, DEFSAULT used if not specified :</span>
** OData4sparql:ALLEGROGRAPHALLEGROGRAPH
** OData4sparql:DEFAULTDEFAULT
** OData4sparql:JENAJENA
** OData4sparql:SPARQL10SPARQL10
** OData4sparql:SPARQL11SPARQL11
** OData4sparql:TOPQUADRANTTOPQUADRANT
** OData4sparql:VIRTUOSOVIRTUOSO 
* <span style="color:#000080;">?vocabularyName</span>



=== {{anchor|Toc489521196}} OData $metadata Inference Queries ===

The model is inferred from the underlying data using the SPARQL queries defined in the OData4sparql.rdf. Currently there is one set of model inference queries corresponding to RDFS+.

==== {{anchor|Toc489521197}} {{anchor|Ref489617509}} http://inova8.com/OData4sparql#associationQuery ====



Provides the definitions of the associations (aka navigationProperties or objectProperties) that will be published in OData endpoint:


* <span style="color:#000080;">?property</span>: URI of the association, aka objectProperty 
* <span style="color:#000080;">?propertyLabel</span>: the name assigned to the property
* <span style="color:#000080;">?domain</span>: the domain of the property
* <span style="color:#000080;">?multipleDomain: the count of the number of domains to which this property belongs</span> 
* <span style="color:#000080;">?range</span>:the range of the property
* <span style="color:#000080;">?multipleRange</span>: the count of the number of ranges to which this property belongs
* <span style="color:#000080;">?maxDomainCardinality</span>: the max cardinality associated with the domain of the property
* <span style="color:#000080;">?minDomainCardinality</span>: the min cardinality associated with the domain of the property 
* <span style="color:#000080;">?domainCardinality:</span> the cardinality associated with the domain of the property 
* <span style="color:#000080;">?maxRangeCardinality</span>: the max cardinality associated with the range of the property
* <span style="color:#000080;">?minRangeCardinality:</span> the min cardinality associated with the range of the property 
* <span style="color:#000080;">?rangeCardinality:</span> the cardinality associated with the range of the property 
* <span style="color:#000080;">?description: a description of the property</span> 



==== {{anchor|Toc489521198}} http://inova8.com/OData4sparql#classQuery ====



Provides the catalog of classes


* <span style="color:#000080;">?class</span>: URI of the class, aka owl:Class or rdfs:Class 
* <span style="color:#000080;">?classLabel</span>: the name assigned to the class 
* <span style="color:#000080;">?baseType: the base type (class) from which the class inherits</span>
* <span style="color:#000080;">?description: a description of the class.</span>



==== {{anchor|Toc489521199}} http://inova8.com/OData4sparql#datatypeQuery (deprecated) ====

A query that defines any additional datatypes


* <span style="color:#000080;">?datatype: a datatype URI</span>



==== {{anchor|Toc489521200}} http://inova8.com/OData4sparql#graphQuery ====

Returns the identities of ontologies:


* <span style="color:#000080;">?graph: the graph URI</span>



==== {{anchor|Toc489521201}} http://inova8.com/OData4sparql#inverseAssociationQuery ====



Provides any inverse associations (aka navigationProperties or objectProperties)


* <span style="color:#000080;">?inverseProperty</span>: URI of the association, aka objectProperty that is inverseOf another property
* <span style="color:#000080;">?inversePropertyLabel:</span> the name assigned to the property 
* <span style="color:#000080;">?property</span>: the corresponding property of which this is the inverse 
* <span style="color:#000080;">?domain</span>: the domain of the property
* <span style="color:#000080;">?multipleDomain</span>: the count of the number of ranges to which this property belongs
* <span style="color:#000080;">?range: </span>the range of the property
* <span style="color:#000080;">?multipleRange</span>: the count of the number of ranges to which this property belongs

* <span style="color:#000080;">?maxDomainCardinality</span>: the max cardinality associated with the domain of the property
* <span style="color:#000080;">?minDomainCardinality</span>: the min cardinality associated with the domain of the property 
* <span style="color:#000080;">?domainCardinality:</span> the cardinality associated with the domain of the property 
* <span style="color:#000080;">?maxRangeCardinality</span>: the max cardinality associated with the range of the property
* <span style="color:#000080;">?minRangeCardinality:</span> the min cardinality associated with the range of the property 
* <span style="color:#000080;">?rangeCardinality:</span> the cardinality associated with the range of the property 
* <span style="color:#000080;">?description: a description of the property</span> 



==== {{anchor|Toc489521202}} http://inova8.com/OData4sparql#operationArgumentQuery ====



Provides a list of arguments (aka parameters) required for the operation query.


* <span style="color:#000080;">?query: the URI of the query</span> 
* <span style="color:#000080;">?varName: the name of the variable as it appears in the declared query</span> 
* <span style="color:#000080;">?property: the identity of the property to which this variable provides values</span> 
* <span style="color:#000080;">?range: the range of the property (note that the domain will always be the query pseudo-class)</span> 
* <span style="color:#000080;">?propertyLabel: the label of the property </span>
* <span style="color:#000080;">?description: a description of the property</span>



==== {{anchor|Toc489521203}} http://inova8.com/OData4sparql#operationAssociationResultQuery ====



Provides a list of the results from the operation query that are associations (aka navigationProperties or objectProperties)


* <span style="color:#000080;">?query: the URI of the query</span> 
* <span style="color:#000080;">?varName: the name of the variable as it appears in the declared query</span> 
* <span style="color:#000080;">?property: the identity of the property to which this variable provides values</span> 
* <span style="color:#000080;">?propertyLabel: the label of the property</span>
* <span style="color:#000080;">?range: the range of the property (note that the domain will always be the query pseudo-class)</span> 
* <span style="color:#000080;">?description: a description of the property</span> 



==== {{anchor|Toc489521204}} http://inova8.com/OData4sparql#operationPropertyResultQuery ====



Provides a list of the results from the operation query that are properties (aka datatypeProperties)


* <span style="color:#000080;">?query: the URI of the query</span> 
* <span style="color:#000080;">?varName: the name of the variable as it appears in the declared query</span> 
* <span style="color:#000080;">?property: the identity of the property to which this variable provides values</span> 
* <span style="color:#000080;">?propertyLabel: the label of the property</span>
* <span style="color:#000080;">?range: the range of the property (note that the domain will always be the query pseudo-class)</span> 
* <span style="color:#000080;">?description: a description of the property</span> 



==== {{anchor|Toc489521205}} http://inova8.com/OData4sparql#operationQuery ====



Provides the text of any query to be published as an operation:


* <span style="color:#000080;">?query: the URI of the query</span> 
* <span style="color:#000080;">?queryLabel: a label assigned to the query</span>
* <span style="color:#000080;">?queryText: the full text of the SPARQL select query</span>
* <span style="color:#000080;">?description: a description of the property</span> <span style="color:#000080;">SPARQL select query</span>



==== {{anchor|Toc489521206}} http://inova8.com/OData4sparql#propertyQuery ====



A group of queries to extract the details of any property (aka datatypeProperty) from the vocabulary. The reason that these are in separate fragments is that some SPARQL processor cannot compose an efficient query when combined into a single SPARQL query.

===== http://inova8.com/OData4sparql#propertyQuery_Cardinality =====



Provides the deduced cardinality for any property:


* <span style="color:#000080;">?property: the URI of the property (aka datatypeProperty)</span> 
* <span style="color:#000080;">?maxCardinality: the property’s maximum cardinality</span> 
* <span style="color:#000080;">?minCardinality: the property’s minimum cardinality</span> 
* <span style="color:#000080;">?cardinality: the property’s cardinality</span>



===== http://inova8.com/OData4sparql#propertyQuery_Domains =====



Deduces the property and domain


* <span style="color:#000080;">?property: the URI of the property (aka datatypeProperty)</span> 
* <span style="color:#000080;">?propertyLabel: a label assigned to the property</span> 
* <span style="color:#000080;">?domain: the domain of the property</span>
* <span style="color:#000080;">?description</span>: a description of the property
* <span style="color:#000080;">?propertyType: the property types, such as owl:annotation.</span>



===== http://inova8.com/OData4sparql#propertyQuery_Ranges =====



Deduces the ranges of the properties


* <span style="color:#000080;">?property: the URI of the property (aka datatypeProperty)</span> 
* <span style="color:#000080;">?range: the range of the property</span>



== {{anchor|Toc489521207}} Example OData to SPARQL Mapping ==

=== {{anchor|Toc489521208}} Example: filtering and limited property selection ===



As an example, a typical requirement is to select some attributes of those entities that match some filter condition:

OData URL request:

<div style="margin-left:0in;margin-right:0in;">/<span style="color:#000000;">Customer()?$filter</span><span style="color:#808080;"><nowiki>=</nowiki></span><span style="color:#000000;">substringof(</span><span style="color:#dc1414;">'San'</span><span style="color:#000000;">,city</span><span style="color:#808080;">/</span><span style="color:#000000;">value)</span><span style="color:#808080;">&</span><span style="color:#000000;">$</span><span style="color:#0000ff;">select</span><span style="color:#808080;"><nowiki>=</nowiki></span><span style="color:#000000;">companyName</span></div>

C#/LINQ query:

<div style="margin-left:0.5in;margin-right:0in;">from c in Customer</div>

<div style="margin-left:0.5in;margin-right:0in;">where c.city.value.Contains("San")</div>

<div style="margin-left:0.5in;margin-right:0in;">select new {c.companyName}</div>

Lambda

<div style="margin-left:0.5in;margin-right:0in;">Customer</div>

<div style="margin-left:0.5in;margin-right:0in;">.Where (c => c.city.Contains ("San"))</div>

<div style="margin-left:0.5in;margin-right:0in;">.Select (</div>

<div style="margin-left:0.5in;margin-right:0in;">c => </div>

<div style="margin-left:0.5in;margin-right:0in;">new </div>

<div style="margin-left:0.5in;margin-right:0in;">{</div>

<div style="margin-left:0.5in;margin-right:0in;">companyName = c.companyName</div>

<div style="margin-left:0.5in;margin-right:0in;">}</div>

<div style="margin-left:0.5in;margin-right:0in;">)</div>


SPARQL:

<div style="margin-left:0.5in;margin-right:0in;">CONSTRUCT {?Customer_s ?Customer_p ?Customer_o .} </div>

<div style="margin-left:0.5in;margin-right:0in;">WHERE { </div>

<div style="margin-left:0.5in;margin-right:0in;">'''''<nowiki>#select all triples about this instance</nowiki>'''''</div>

<div style="margin-left:1in;margin-right:0in;">?Customer_s ?Customer_p ?Customer_o .</div>

<div style="margin-left:1in;margin-right:0in;">'''''<nowiki>#limit predicates to those requested</nowiki>'''''</div>

<div style="margin-left:1in;margin-right:0in;">VALUES(?Customer_p){(northwind:companyName)}. </div>

<div style="margin-left:1in;margin-right:0in;">'''''<nowiki>#select entities of interest</nowiki>'''''</div>

<div style="margin-left:1in;margin-right:0in;">{ SELECT ?Customer_s </div>

<div style="margin-left:1.5in;margin-right:0in;">WHERE { </div>

<div style="margin-left:2in;margin-right:0in;">'''''<nowiki>#limit to instances of the corresponding type</nowiki>'''''</div>

<div style="margin-left:2in;margin-right:0in;">?Customer_s a ?class . </div>

<div style="margin-left:2in;margin-right:0in;">?class (rdfs:subClassOf)* northwind:Customer . </div>

<div style="margin-left:2in;margin-right:0in;">'''''<nowiki>#add the filter condition</nowiki>'''''</div>

<div style="margin-left:2in;margin-right:0in;">?Customer_s northwind:city ?city_value .</div>

<div style="margin-left:2in;margin-right:0in;">FILTER ( CONTAINS( ?city_value , "San" ) ) </div>

<div style="margin-left:1.5in;margin-right:0in;">}</div>

<div style="margin-left:1in;margin-right:0in;">}</div>

<div style="margin-left:0.5in;margin-right:0in;">}</div>

=== {{anchor|Toc489521209}} Example: aggregation ===

Another example is that of counting the entity instances:

OData URL request:

<div style="margin-left:0in;margin-right:0in;">/Customer()/$count</div>

C#/LINQ query:

<div style="margin-left:0.5in;margin-right:0in;">(from c in Customer</div>

<div style="margin-left:0.5in;margin-right:0in;">select c).Count()</div>

SPARQL:

<div style="margin-left:0.5in;margin-right:0in;">SELECT (COUNT( DISTINCT ?Customer_s ) AS ?COUNT)</div>

<div style="margin-left:0.5in;margin-right:0in;">WHERE { </div>

<div style="margin-left:0.5in;margin-right:0in;">'''''<nowiki>#select entities of interest</nowiki>'''''</div>

<div style="margin-left:1in;margin-right:0in;">{ SELECT ?Customer_s </div>

<div style="margin-left:1.5in;margin-right:0in;">WHERE { </div>

<div style="margin-left:2in;margin-right:0in;">'''''<nowiki>#limit to instances of the corresponding type</nowiki>'''''</div>

<div style="margin-left:2in;margin-right:0in;">?Customer_s a ?class . </div>

<div style="margin-left:2in;margin-right:0in;">?class (rdfs:subClassOf)* northwind:Customer .</div>

<div style="margin-left:1.5in;margin-right:0in;">}</div>

<div style="margin-left:1in;margin-right:0in;">}</div>

<div style="margin-left:0.5in;margin-right:0in;">}</div>


As can be seen the SPARQL query follows exactly the same pattern as all other OData to SPARQL query mappings

=== {{anchor|Toc489521210}} Example: query limited to particular instances ===

Rather than filtering, we might want to query for a particular instance of an entity. The instance will be identified by its QName within the OData request, however the URL could be used as well.

OData URL request:

<div style="margin-left:0in;margin-right:0in;">/Customer('northwind:FAMIA') </div>

C#/LINQ query:

<div style="margin-left:0.5in;margin-right:0in;">Customer.Where (c =>c.Id == "northwind:FAMIA")</div>

Lambda

<div style="margin-left:0.5in;margin-right:0in;">Customer</div>

<div style="margin-left:0.5in;margin-right:0in;">.Where (c => (c.Id == "northwind:FAMIA"))</div>

<div style="margin-left:0.5in;margin-right:0in;">.Select (</div>

<div style="margin-left:0.5in;margin-right:0in;">c => </div>

<div style="margin-left:0.5in;margin-right:0in;">new </div>

<div style="margin-left:0.5in;margin-right:0in;">{</div>

<div style="margin-left:0.5in;margin-right:0in;">Customer_orders = c.Customer_orders</div>

<div style="margin-left:0.5in;margin-right:0in;">}</div>

<div style="margin-left:0.5in;margin-right:0in;">)</div>


SPARQL:

<div style="margin-left:0.5in;margin-right:0in;">CONSTRUCT {?Customer_s ?Customer_p ?Customer_o .} </div>

<div style="margin-left:0.5in;margin-right:0in;">WHERE { </div>

<div style="margin-left:0.5in;margin-right:0in;">'''''<nowiki>#select all triples about this instance</nowiki>'''''</div>

<div style="margin-left:1in;margin-right:0in;">?Customer_s ?Customer_p ?Customer_o .</div>

<div style="margin-left:1in;margin-right:0in;">'''''<nowiki>#limit predicates to those specified in the metadata</nowiki>'''''</div>

<div style="margin-left:1in;margin-right:0in;">VALUES(?Customer_p){(rdfs:label)…(northwind:orders)} </div>

<div style="margin-left:0.5in;margin-right:0in;">'''''<nowiki>#select entities of interest</nowiki>'''''</div>

<div style="margin-left:1in;margin-right:0in;">{ SELECT ?Customer_s </div>

<div style="margin-left:1.5in;margin-right:0in;">WHERE { </div>

<div style="margin-left:1.5in;margin-right:0in;">'''''<nowiki>#provide the key for the entity</nowiki>'''''</div>

<div style="margin-left:1.5in;margin-right:0in;">VALUES(?Customer_s) {(northwind:FAMIA)} </div>

<div style="margin-left:1.5in;margin-right:0in;">}</div>

<div style="margin-left:1in;margin-right:0in;">}</div>

<div style="margin-left:0.5in;margin-right:0in;">}</div>

=== {{anchor|Toc489521211}} Example: Navigating through object-properties ===

OData, like OWL, distinguishes between datatype and object properties. The former are simply the properties of an entity, whilst the latter are navigation properties that allow navigation through a foreign-key to another entity.

OData URL request:

<div style="margin-left:0in;margin-right:0in;">/Customer('northwind:FAMIA')/Customer_orders</div>

C#/LINQ query:

<div style="margin-left:0in;margin-right:0in;">from c in Customer</div>

<div style="margin-left:0in;margin-right:0in;">where c.Id == "northwind:FAMIA"</div>

<div style="margin-left:0in;margin-right:0in;">select new {c.Customer_orders}</div>


Lambda: 

<div style="margin-left:0.5in;margin-right:0in;">Customer</div>

<div style="margin-left:0.5in;margin-right:0in;">.Where (c => (c.Id == "northwind:FAMIA"))</div>

<div style="margin-left:0.5in;margin-right:0in;">.Select (</div>

<div style="margin-left:0.5in;margin-right:0in;">c => </div>

<div style="margin-left:0.5in;margin-right:0in;">new </div>

<div style="margin-left:0.5in;margin-right:0in;">{</div>

<div style="margin-left:0.5in;margin-right:0in;">Customer_orders = c.Customer_orders</div>

<div style="margin-left:0.5in;margin-right:0in;">}</div>

<div style="margin-left:0.5in;margin-right:0in;">)</div>


SPARQL:

<div style="margin-left:0.5in;margin-right:0in;">CONSTRUCT {?Order_s ?Order_p ?Order_o .} </div>

<div style="margin-left:0.5in;margin-right:0in;">WHERE { </div>

<div style="margin-left:0.5in;margin-right:0in;">'''''<nowiki>#select all triples about this instance</nowiki>'''''</div>

<div style="margin-left:1in;margin-right:0in;">?Order_s ?Order_p ?Order_o .</div>

<div style="margin-left:1in;margin-right:0in;">'''''<nowiki>#limit predicates to those specified in the metadata</nowiki>'''''</div>

<div style="margin-left:1in;margin-right:0in;">VALUES(?Order_p){(rdfs:label)...(northwind:order_Details)} . </div>

<div style="margin-left:0.5in;margin-right:0in;">'''''<nowiki>#select entities of interest</nowiki>'''''</div>

<div style="margin-left:1in;margin-right:0in;">{ SELECT ?Order_s </div>

<div style="margin-left:1.5in;margin-right:0in;">WHERE { </div>

<div style="margin-left:1in;margin-right:0in;">'''''<nowiki>#find associated entity corresponding to entity</nowiki>'''''</div>

<div style="margin-left:1.5in;margin-right:0in;">northwind:FAMIA northwind:orders ?Order_s .</div>

<div style="margin-left:1.5in;margin-right:0in;">}</div>

<div style="margin-left:1in;margin-right:0in;">}</div>

<div style="margin-left:0.5in;margin-right:0in;">}</div>


=== {{anchor|Toc489521212}} Example: Expanding all object properties ===

The OData request in the previous example is limited to a single entity. Normally associated entities are returned, not inline, but as reference links to the details of the entity. If one wants these associated entities to be included inline then the request is as follows:


OData URL request:

<div style="margin-left:0in;margin-right:0in;">/<span style="color:#000000;"> </span>Customer()?$expand=Customer_orders</div>

SPARQL:

The query occurs in two stages. The first query determines the set of entities, as described in the prior examples. The second query finds the inline details.

<div style="margin-left:0.5in;margin-right:0in;">CONSTRUCT {?Order_s ?Order_p ?Order_o .} </div>

<div style="margin-left:1in;margin-right:0in;">WHERE { </div>

<div style="margin-left:0.5in;margin-right:0in;">'''''<nowiki>#select all triples about this instance</nowiki>'''''</div>

<div style="margin-left:1in;margin-right:0in;">?Order_s ?Order_p ?Order_o .</div>

<div style="margin-left:1in;margin-right:0in;">'''''<nowiki>#limit predicates to those specified in the metadata or the query</nowiki>'''''</div>

<div style="margin-left:1in;margin-right:0in;">VALUES(?Order_p){(rdfs:label) ... (northwind:order_Details)} . </div>

<div style="margin-left:0.5in;margin-right:0in;">'''''<nowiki>#select entities of interest</nowiki>'''''</div>

<div style="margin-left:1in;margin-right:0in;">{ SELECT ?Order_s </div>

<div style="margin-left:1.5in;margin-right:0in;">WHERE { </div>

<div style="margin-left:1.5in;margin-right:0in;">'''''<nowiki>#provide entities to be expanded from previous query</nowiki>'''''</div>

<div style="margin-left:1.5in;margin-right:0in;">VALUES(?Order_s) {( northwind:Order_10650) ...(northwind:Order_10581)} </div>

<div style="margin-left:1.5in;margin-right:0in;">}</div>

<div style="margin-left:1in;margin-right:0in;">}</div>

<div style="margin-left:0.5in;margin-right:0in;">}</div>


=== {{anchor|Toc489521213}} Example: Expanding collections using Lambda ‘Any’ ===

The OData request in the previous example are limited to values that are ‘scalars’. Within RDF any entity can have zero, one or many instances of a predicate. Thus a more correct mapping is that all entity attributes are collections of values with zero, one, or many values. 

This example queries for any customer with any value of city that contains the string “San”.


OData URL request:

<div style="margin-left:0in;margin-right:0in;">/<span style="color:#000000;">Customer()?$filter</span><span style="color:#808080;"><nowiki>=</nowiki></span><span style="color:#000000;">city</span><span style="color:#808080;">/any</span><span style="color:#000000;">(x:substringof(</span><span style="color:#dc1414;">'San'</span><span style="color:#000000;">,x))</span></div>

Lambda:

<div style="margin-left:0.5in;margin-right:0in;">Customer&nbsp;&nbsp; .Where (c => c.city.Any (x => x.value.Contains ("San")))&nbsp;&nbsp; .Select (c => c)</div>

SPARQL:

<div style="margin-left:0.5in;margin-right:0in;">CONSTRUCT {?Customer_s ?Customer_p ?Customer_o .} </div>

<div style="margin-left:1in;margin-right:0in;">WHERE { ?Customer_s ?Customer_p ?Customer_o . </div>

<div style="margin-left:1in;margin-right:0in;">{ SELECT ?Customer_s </div>

<div style="margin-left:1.5in;margin-right:0in;">WHERE { </div>

<div style="margin-left:1.5in;margin-right:0in;">'''''<nowiki>#limit to instances of the corresponding type</nowiki>'''''</div>

<div style="margin-left:1.5in;margin-right:0in;">?Customer_s a ?class .</div>

<div style="margin-left:1.5in;margin-right:0in;">?class (rdfs:subClassOf)* northwind:Customer . </div>

<div style="margin-left:1in;margin-right:0in;">'''''<nowiki>#add the ‘any’ lambda filter condition</nowiki>'''''</div>

<div style="margin-left:1.5in;margin-right:0in;">?Customer_s northwind:city ?city_value .</div>

<div style="margin-left:1.5in;margin-right:0in;">FILTER ( ?city_value CONTAINS( , "San" ) )</div>

<div style="margin-left:1.5in;margin-right:0in;">}</div>

<div style="margin-left:1in;margin-right:0in;">}</div>

<div style="margin-left:0.5in;margin-right:0in;">}</div>


=== {{anchor|Toc489521214}} Example: Expanding collections using Lambda ‘All’ ===

The OData request in the previous example are limited to values that are ‘scalars’. Within RDF any entity can have zero, one or many instances of a predicate. Thus a more correct mapping is that all entity attributes are collections of values with zero, one, or many values. 


This example queries for any customer such that all values of city contain the string “San”.


OData URL request:

<div style="margin-left:0in;margin-right:0in;">/<span style="color:#000000;">Customer()?$filter</span><span style="color:#808080;"><nowiki>=</nowiki></span><span style="color:#000000;">city</span><span style="color:#808080;">/all</span><span style="color:#000000;">(x:substringof(</span><span style="color:#dc1414;">'San'</span><span style="color:#000000;">,x))</span></div>

Lambda:

<div style="margin-left:0.5in;margin-right:0in;">Customer&nbsp;&nbsp; .Where (c => c.city.All (x => x.Contains ("San")))&nbsp;&nbsp; .Select (c => c)</div>

SPARQL:

<div style="margin-left:0.5in;margin-right:0in;">CONSTRUCT {?Customer_s ?Customer_p ?Customer_o .} </div>

<div style="margin-left:1in;margin-right:0in;">WHERE { ?Customer_s ?Customer_p ?Customer_o . </div>

<div style="margin-left:1in;margin-right:0in;">{ SELECT ?Customer_s </div>

<div style="margin-left:1.5in;margin-right:0in;">WHERE { </div>

<div style="margin-left:1.5in;margin-right:0in;">'''''<nowiki>#limit to instances of the corresponding type</nowiki>'''''</div>

<div style="margin-left:1.5in;margin-right:0in;">?Customer_s a ?class .</div>

<div style="margin-left:1.5in;margin-right:0in;">?class (rdfs:subClassOf)* northwind:Customer . </div>

<div style="margin-left:1.5in;margin-right:0in;">'''''<nowiki>#add the predicates required for the lambda filter</nowiki>'''''</div>

<div style="margin-left:1.5in;margin-right:0in;">?Customer_s northwind:city ?city_value .</div>

<div style="margin-left:1.5in;margin-right:0in;">} </div>

<div style="margin-left:1.5in;margin-right:0in;">GROUP BY ?Customer_s </div>

<div style="margin-left:1.5in;margin-right:0in;">'''''<nowiki>#add the ‘all’ lambda filter condition. Uses arithmetic ‘addition’ of boolean conditions</nowiki>'''''</div>

<div style="margin-left:1.5in;margin-right:0in;">HAVING(AVG(IF( CONTAINS( ?city_v alue , "San" ) ,1,0))=1)</div>

<div style="margin-left:1in;margin-right:0in;">}</div>

<div style="margin-left:0.5in;margin-right:0in;">}</div>


== {{anchor|Toc489521215}} Example Queries ==

The following illustrates the SPARQL generated for the corresponding OData query

=== {{anchor|Toc489521216}} NW/Customer?$top=3 ===



CONSTRUCT {

<nowiki>#targetEntityIdentifier</nowiki>

?Customer_s <http://targetEntity> true .

<nowiki>#constructType</nowiki>

?Customer_s a <http://northwind.com/model/Customer> .

<nowiki>#constructPath</nowiki>

?Customer_s ?Customer_p ?Customer_o .

<nowiki>#constructExpandSelect</nowiki>

}

WHERE {

<nowiki>#clausesPathProperties</nowiki>

{

?Customer_s ?Customer_p ?Customer_o .

FILTER(!isIRI(?Customer_o) && !isBLANK(?Customer_o))

}

<nowiki>#clausesExpandSelect</nowiki>

<nowiki>#selectExpand</nowiki>

{SELECT

?Customer_s

WHERE {

<nowiki>#filter</nowiki>

<nowiki>#clausesFilter</nowiki>

<nowiki>#clausesExpandFilter</nowiki>

<nowiki>#selectPath</nowiki>

{SELECT DISTINCT

?Customer_s

WHERE {

<nowiki>#filter</nowiki>

<nowiki>#clausesPath</nowiki>

?Customer_s <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> ?class .

?class (<http://www.w3.org/2000/01/rdf-schema#subClassOf>)* <http://northwind.com/model/Customer> .

<nowiki>#clausesFilter</nowiki>

<nowiki>#clausesExpandFilter</nowiki>

} GROUP BY ?Customer_s LIMIT 3

}

}

}

} LIMIT 10000


=== {{anchor|Toc489521217}} NW/Customer('NWD%3ACustomer-ALFKI') ===



CONSTRUCT {

<nowiki>#targetEntityIdentifier</nowiki>

?Customer_s <http://targetEntity> true .

<nowiki>#constructType</nowiki>

?Customer_s a <http://northwind.com/model/Customer> .

<nowiki>#constructPath</nowiki>

?Customer_s ?Customer_p ?Customer_o .

<nowiki>#constructExpandSelect</nowiki>

}

WHERE {

<nowiki>#clausesPathProperties</nowiki>

{

?Customer_s ?Customer_p ?Customer_o .

FILTER(!isIRI(?Customer_o) && !isBLANK(?Customer_o))

}

<nowiki>#clausesExpandSelect</nowiki>

<nowiki>#selectExpand</nowiki>

{SELECT

?Customer_s

WHERE {

<nowiki>#filter</nowiki>

<nowiki>#clausesPath</nowiki>

VALUES(?Customer_s) {(<http://northwind.com/Customer-ALFKI>)}

<nowiki>#clausesFilter</nowiki>

<nowiki>#clausesExpandFilter</nowiki>

}

}

} LIMIT 10000


<div style="color:#fe8637;"></div>

== {{anchor|Ref488130830}} {{anchor|Toc489521218}} Example Updatable Operations ==

=== {{anchor|Toc489521219}} Customer_Order ===

A merge of the customer and their order. Somewhat contrived as the navigation properties linking these two entities provide much the same information, but this example helps to illustrate updatable operations.

==== {{anchor|Toc489521220}} Operation Query ====

This query merges all of the orders made by a customer, assuming there can be 0, 1, or many orders per customer.


spin:body:


<div style="margin-left:0.5in;margin-right:0in;">SELECT <span style="color:#000080;">?customer</span> <span style="color:#000080;">?customerCompanyName</span> <span style="color:#000080;">?customerCity</span> <span style="color:#000080;">?order</span> <span style="color:#000080;">?shipCity</span> </div>

<div style="margin-left:0.5in;margin-right:0in;">WHERE{</div>

<div style="margin-left:0.5in;margin-right:0in;"><span style="color:#000080;">?customer</span> a <http://northwind.com/model/Customer> .</div>

<div style="margin-left:0.5in;margin-right:0in;"><span style="color:#800080;">'''OPTIONAL'''</span>{<span style="color:#000080;">?customer</span> <http://northwind.com/model/customerCompanyName> <span style="color:#000080;">?customerCompanyName</span> }</div>

<div style="margin-left:0.5in;margin-right:0in;"><span style="color:#800080;">'''OPTIONAL'''</span>{<span style="color:#000080;">?customer</span> <http://northwind.com/model/customerCity> <span style="color:#000080;">?customerCity</span> } </div>

<div style="margin-left:0.5in;margin-right:0in;"><span style="color:#800080;">'''OPTIONAL'''</span>{ <span style="color:#000080;">?order</span> <http://northwind.com/model/customer> <span style="color:#000080;">?customer</span> . </div>

<div style="margin-left:0.5in;margin-right:0in;"><span style="color:#800080;">'''OPTIONAL'''</span>{ <span style="color:#000080;">?order</span> <http://northwind.com/model/<span style="color:#0000ff;">shipCity></span> <span style="color:#000080;">?shipCity</span> }</div>

<div style="margin-left:0.5in;margin-right:0in;">} </div>

<div style="margin-left:0.5in;margin-right:0in;">}</div>


sp:resultsVariables



{| style="border-spacing:0;width:5.0625in;"
|- style="border:0.5pt solid #000000;padding-top:0in;padding-bottom:0in;padding-left:0.0785in;padding-right:0.075in;"
|| sp:variable
|| spl:predicate
|| rdfs:range
|- style="border:0.5pt solid #000000;padding-top:0in;padding-bottom:0in;padding-left:0.0785in;padding-right:0.075in;"
|| <span style="color:#000080;">?customer</span> 
|| model:customer_Order_customer
|| model:Customer
|- style="border:0.5pt solid #000000;padding-top:0in;padding-bottom:0in;padding-left:0.0785in;padding-right:0.075in;"
|| <span style="color:#000080;">?customerCompanyName</span>
|| model:customer_Order_customer<span style="color:#000080;">CompanyName</span>
|| xsd:string
|- style="border:0.5pt solid #000000;padding-top:0in;padding-bottom:0in;padding-left:0.0785in;padding-right:0.075in;"
|| <span style="color:#000080;">?customerCity</span> 
|| model:customer_Order_customer<span style="color:#000080;">City</span>
|| xsd:string
|- style="border:0.5pt solid #000000;padding-top:0in;padding-bottom:0in;padding-left:0.0785in;padding-right:0.075in;"
|| <span style="color:#000080;">?order</span>
|| model:customer_Order_<span style="color:#000080;">order</span>
|| model:Order
|- style="border:0.5pt solid #000000;padding-top:0in;padding-bottom:0in;padding-left:0.0785in;padding-right:0.075in;"
|| <span style="color:#000080;">?shipCity</span>
|| model:customer_Order_<span style="color:#000080;">shipCity</span>
|| xsd:string
|-
|}


==== {{anchor|Toc489521221}} Operation DELETE ====



Delete will only remove the order, not the customer. When an order is deleted all line items of that order will be deleted as well to avoid orphaned OrderDetails.


The values defining what is to be DELETED are substituted for the following string


<div style="margin-left:0.5in;margin-right:0in;"><nowiki>##DELETEVALUES(?customer </nowiki>?customerCompanyName ?customerCity ?order ?shipCity )##</div>


<div style="margin-left:0.5in;margin-right:0in;">(<http://northwind.com/Customer-BERGS> UNDEF UNDEF <http://northwind.com/Order-10280> UNDEF)</div>


Note that the use of the ?OLD prefix for the variables is simply a convention adopted to clarify what is being deleted and what might be inserted. The advantage of this convention is seen in the UPDATE operation.


odata4sparql:deleteBody:


<div style="margin-left:0.5in;margin-right:0in;">DELETE{</div>

<div style="margin-left:1in;margin-right:0in;">?OLDorder <http://northwind.com/model/customer> ?OLDcustomer .</div>

<div style="margin-left:1in;margin-right:0in;">?OLDorder ?OLDpredicate ?OLDobject .</div>

<div style="margin-left:1in;margin-right:0in;">?OLDorder ?OLDorderPredicate ?OLDorderObject .</div>

<div style="margin-left:1in;margin-right:0in;">?OLDorderDetail ?OLDorderDetailPredicate ?OLDorderDetailObject .</div>

<div style="margin-left:0.5in;margin-right:0in;">}WHERE{</div>

<div style="margin-left:0.5in;margin-right:0in;"><nowiki># Use VALUES to set the ‘incoming’ values posted</nowiki></div>

<div style="margin-left:0.5in;margin-right:0in;">VALUES(?OLDcustomer ?OLDcustomerCompanyName ?OLDcustomerCity ?OLDorder ?OLDshipCity ){</div>

<div style="margin-left:0.5in;margin-right:0in;"><nowiki>##DELETEVALUES(?customer </nowiki>?customerCompanyName ?customerCity ?order ?shipCity )##</div>

<div style="margin-left:0.5in;margin-right:0in;">(<http://northwind.com/Customer-BERGS> UNDEF UNDEF <http://northwind.com/Order-10280> UNDEF)</div>

<div style="margin-left:0.5in;margin-right:0in;">}</div>

<div style="margin-left:0.5in;margin-right:0in;"><nowiki># Use the same core query graph pattern as the Operation Query</nowiki></div>

<div style="margin-left:0.5in;margin-right:0in;">{ ?OLDcustomer a <http://northwind.com/model/Customer> .</div>

<div style="margin-left:0.5in;margin-right:0in;">OPTIONAL{?OLDcustomer <http://northwind.com/model/customerCompanyName> ?OLDcustomerCompanyName }</div>

<div style="margin-left:0.5in;margin-right:0in;">OPTIONAL{?OLDcustomer <http://northwind.com/model/customerCity> ?OLDcustomerCity } </div>

<div style="margin-left:0.5in;margin-right:0in;">OPTIONAL{ ?OLDorder <http://northwind.com/model/customer> ?OLDcustomer . </div>

<div style="margin-left:0.5in;margin-right:0in;">OPTIONAL{ ?OLDorder <http://northwind.com/model/shipCity> ?OLDshipCity }</div>

<div style="margin-left:0.5in;margin-right:0in;">} </div>

<div style="margin-left:0.5in;margin-right:0in;">}</div>

<div style="margin-left:1in;margin-right:0in;"><nowiki># Find all order predicate statements that need to be deleted</nowiki></div>

<div style="margin-left:1in;margin-right:0in;"><nowiki># and then union all statements related to dependent orderDetails.</nowiki></div>

<div style="margin-left:1in;margin-right:0in;">{</div>

<div style="margin-left:1in;margin-right:0in;">?OLDorder ?OLDorderPredicate ?OLDorderObject</div>

<div style="margin-left:1in;margin-right:0in;">}UNION{</div>

<div style="margin-left:1in;margin-right:0in;">?OLDorderDetail <http://northwind.com/model/order> ?OLDorder .</div>

<div style="margin-left:1in;margin-right:0in;">?OLDorderDetail ?OLDorderDetailPredicate ?OLDorderDetailObject .</div>

<div style="margin-left:1in;margin-right:0in;">}</div>

<div style="margin-left:0.5in;margin-right:0in;">}</div>

==== {{anchor|Toc489521222}} Operation INSERT ====



Insert allows one to construct a customer and an order. The POST will be provided as a set of property values for the Customer_Order entity. These property values are used to construct the VALUES statement


The values defining what is to be DELETED are substituted for the following string


<div style="margin-left:0in;margin-right:0in;"><nowiki>##INSERTVALUES(?customer </nowiki>?customerCompanyName ?customerCity ?order ?shipCity )##</div>


<div style="margin-left:0in;margin-right:0in;">(<http://northwind.com/Customer-BERGS> UNDEF UNDEF <http://northwind.com/Order-10280> UNDEF)</div>


Note that the use of the ?NEW prefix for the variables is simply a convention adopted to clarify what is being inserted and what might be deleted. The advantage of this convention is seen in the UPDATE operation.


odata4sparql:insertBody:


<div style="margin-left:0.5in;margin-right:0in;">INSERT{</div>

<div style="margin-left:1in;margin-right:0in;"><nowiki># the graph pattern from which the query graph pattern selects its data</nowiki></div>

<div style="margin-left:1in;margin-right:0in;">?NEWcustomer a <http://northwind.com/model/Customer> .</div>

<div style="margin-left:1in;margin-right:0in;">?NEWcustomer <http://northwind.com/model/customerCompanyName> ?NEWcustomerCompanyName .</div>

<div style="margin-left:1in;margin-right:0in;">?NEWcustomer <http://northwind.com/model/customerCity> ?NEWcustomerCity .</div>

<div style="margin-left:1in;margin-right:0in;">?NEWorder <http://northwind.com/model/customer> ?NEWcustomer . </div>

<div style="margin-left:1in;margin-right:0in;">?NEWorder <http://northwind.com/model/shipCity> ?NEWshipCity .</div>

<div style="margin-left:0.5in;margin-right:0in;">}WHERE{</div>

<div style="margin-left:0.5in;margin-right:0in;"><nowiki># Use VALUES to set the ‘incoming’ values posted</nowiki></div>

<div style="margin-left:1in;margin-right:0in;">VALUES(?NEWcustomer ?NEWcustomerCompanyName ?NEWcustomerCity ?NEWorder ?NEWshipCity ){</div>

<div style="margin-left:1in;margin-right:0in;"><nowiki>##INSERTVALUES(?customer </nowiki>?customerCompanyName ?customerCity ?order ?shipCity )##</div>

<div style="margin-left:1in;margin-right:0in;">(<http://northwind.com/Customer-BERGS> UNDEF UNDEF <http://northwind.com/Order-10280> UNDEF)</div>

<div style="margin-left:1in;margin-right:0in;">}</div>

<div style="margin-left:0.5in;margin-right:0in;">}</div>

==== {{anchor|Toc489521223}} Operation UPDATE ====



Update allows an existing ‘garph pattern’ to be updated. In SPARQL an UPDAYTE operation is a combination of a DELRETE followed by an INSERT as follows:


The values defining what is to be DELETE’d and then INSERT’ed are substituted for the following string


<div style="margin-left:0.5in;margin-right:0in;"><nowiki>##DELETEVALUES(?customer </nowiki>?customerCompanyName ?customerCity ?order ?shipCity )##</div>

<div style="margin-left:0.5in;margin-right:0in;">(<http://northwind.com/Customer-BERGS> UNDEF UNDEF <http://northwind.com/Order-10280> UNDEF)</div>


<div style="margin-left:0in;margin-right:0in;"><nowiki>##INSERTVALUES(?customer </nowiki>?customerCompanyName ?customerCity ?order ?shipCity )##</div>

<div style="margin-left:0in;margin-right:0in;">(<http://northwind.com/Customer-BERGS> UNDEF UNDEF <http://northwind.com/Order-10280> UNDEF)</div>


Note that the use of the ?NEW and ?OLD prefix for the variables is simply a convention adopted to clarify what is being inserted and deleted. 


odata4sparql:updateBody:


<div style="margin-left:0.5in;margin-right:0in;"><span style="color:#800000;">'''DELETE'''</span>{</div>

<div style="margin-left:0.5in;margin-right:0in;"><span style="color:#800000;">'''<nowiki># Delete the graph pattern for the values that are going to be updated</nowiki>'''</span></div>

<div style="margin-left:1in;margin-right:0in;">?OLDcustomer <http://northwind.com/model/customerCompanyName> ?OLDcustomerCompanyName .</div>

<div style="margin-left:1in;margin-right:0in;">?OLDcustomer <http://northwind.com/model/customerCity> ?OLDcustomerCity .</div>

<div style="margin-left:1in;margin-right:0in;">?OLDorder <http://northwind.com/model/customer> ?OLDcustomer .</div>

<div style="margin-left:1in;margin-right:0in;">?OLDorder <http://northwind.com/model/shipCity> ?OLDshipCity .</div>

<div style="margin-left:0.5in;margin-right:0in;">}INSERT{</div>

<div style="margin-left:0.5in;margin-right:0in;"><nowiki># Insert the new values that are provided in the PUT</nowiki></div>

<div style="margin-left:0.5in;margin-right:0in;"><span style="color:#800080;">'''?NEWcustomer '''</span><http://northwind.com/model/<span style="color:#800080;">'''customerCompanyName> ?NEWcustomerCompanyName .'''</span></div>

<div style="margin-left:0.5in;margin-right:0in;"><span style="color:#800080;">'''?NEWcustomer '''</span><http://northwind.com/model/<span style="color:#800080;">'''customerCity> ?NEWcustomerCity .'''</span></div>

<div style="margin-left:0.5in;margin-right:0in;"><span style="color:#800080;">'''?NEWorder '''</span><http://northwind.com/model/<span style="color:#800080;">'''customer> ?NEWcustomer . '''</span></div>

<div style="margin-left:1in;margin-right:0in;"><span style="color:#800080;">'''?NEWorder '''</span><http://northwind.com/model/<span style="color:#800080;">'''shipCity> ?NEWshipCity .'''</span></div>

<div style="margin-left:0.5in;margin-right:0in;">}<span style="color:#800080;">'''WHERE'''</span>{</div>

<div style="margin-left:0.5in;margin-right:0in;"><nowiki># Declares the values but leave the non-primary key fields (non URI) UNDEF</nowiki></div>

<div style="margin-left:1in;margin-right:0in;">VALUES(?OLDcustomer ?OLDcustomerCompanyName ?OLDcustomerCity ?OLDorder ?OLDshipCity ){</div>

<div style="margin-left:1in;margin-right:0in;"><nowiki>##DELETEVALUES(?customer </nowiki>?customerCompanyName ?customerCity ?order ?shipCity )##</div>

<div style="margin-left:1in;margin-right:0in;">(<http://northwind.com/Customer-BERGS> UNDEF UNDEF <http://northwind.com/Order-10280> UNDEF)</div>

<div style="margin-left:1in;margin-right:0in;">} </div>

<div style="margin-left:0.5in;margin-right:0in;"><nowiki># Use VALUES to set the ‘incoming’ values posted</nowiki></div>

<div style="margin-left:1in;margin-right:0in;">VALUES(?NEWcustomer ?NEWcustomerCompanyName ?NEWcustomerCity ?NEWorder ?NEWshipCity ){</div>

<div style="margin-left:1in;margin-right:0in;"><nowiki>##INSERTVALUES(?customer </nowiki>?customerCompanyName ?customerCity ?order ?shipCity )##</div>

<div style="margin-left:1in;margin-right:0in;">(<http://northwind.com/Customer-BERGS> "customerCompanyName" "customerCity" <http://northwind.com/Order-10280> "shipCity")</div>

<div style="margin-left:1in;margin-right:0in;">}</div>

<div style="margin-left:0.5in;margin-right:0in;"><span style="color:#800080;">'''<nowiki># Use the same core query graph pattern as the Operation Query to find the URIs of things to be deleted</nowiki>'''</span></div>

<div style="margin-left:0.5in;margin-right:0in;"><span style="color:#800080;">'''{ ?OLDcustomer a '''</span><http://northwind.com/model/<span style="color:#800080;">'''Customer> .'''</span></div>

<div style="margin-left:0.5in;margin-right:0in;"><span style="color:#800080;">'''OPTIONAL{?OLDcustomer '''</span><http://northwind.com/model/<span style="color:#800080;">'''customerCompanyName> ?OLDcustomerCompanyName }'''</span></div>

<div style="margin-left:0.5in;margin-right:0in;"><span style="color:#800080;">'''OPTIONAL{?OLDcustomer '''</span><http://northwind.com/model/<span style="color:#800080;">'''customerCity> ?OLDcustomerCity } '''</span></div>

<div style="margin-left:0.5in;margin-right:0in;"><span style="color:#800080;">'''OPTIONAL{ ?OLDorder '''</span><http://northwind.com/model/<span style="color:#800080;">'''customer> ?OLDcustomer . '''</span></div>

<div style="margin-left:0.5in;margin-right:0in;"><span style="color:#800080;">'''OPTIONAL{ ?OLDorder '''</span><http://northwind.com/model/<span style="color:#800080;">'''shipCity> ?OLDshipCity }'''</span></div>

<div style="margin-left:0.5in;margin-right:0in;"><span style="color:#800080;">'''} '''</span></div>

<div style="margin-left:0.5in;margin-right:0in;"><span style="color:#800080;">'''}'''</span></div>

<div style="margin-left:0.5in;margin-right:0in;"><span style="color:#800080;">'''}'''</span></div>

==== {{anchor|Toc489521224}} Operation UPDATE PROPERTY ====



This is an operation that permits the update of a single property associated with the operation. To be emulated in SPARQL it is necessary to locate the original statement(s), deleted them, and then insert their replacements. Thus the SPARQL query uses the supplied DELETEVALUES from which the variables that constitute the pseudo-primary key can be used to find the corresponding objects. Then the predicate is found. One point to note is that the application code will not know the subject associated with the predicate, therefore there is a section in the query that locates the predicate, and then BINDS the subject with the ?OLDsubject variable.


Note that this pattern will work for one or more predicate, value pairs.


odata4sparql:updatePropertyBody:


<div style="margin-left:0.5in;margin-right:0in;"><span style="color:#800000;">'''DELETE'''</span>{</div>

<div style="margin-left:0.5in;margin-right:0in;"><span style="color:#808080;"><nowiki># Delete the statement(s) </nowiki></span></div>

<div style="margin-left:0.5in;margin-right:0in;"><span style="color:#000080;">?OLDsubject</span> <span style="color:#000080;">?property</span> <span style="color:#000080;">?OLDvalue</span> .</div>

<div style="margin-left:0.5in;margin-right:0in;">}<span style="color:#800000;">'''INSERT'''</span>{</div>

<div style="margin-left:0.5in;margin-right:0in;"><span style="color:#808080;"><nowiki># Insert </nowiki>the updated statement</span></div>

<div style="margin-left:0.5in;margin-right:0in;"><span style="color:#000080;">?OLDsubject</span> <span style="color:#000080;">?property</span> <span style="color:#000080;">?value</span> .</div>

<div style="margin-left:0.5in;margin-right:0in;">}<span style="color:#800080;">'''WHERE'''</span>{</div>

<div style="margin-left:0.5in;margin-right:0in;"><span style="color:#808080;"><nowiki># Declares the values but leave the non-primary key fields (non URI) UNDEF</nowiki></span></div>

<div style="margin-left:0.5in;margin-right:0in;"><span style="color:#800080;">'''VALUES'''</span>(<span style="color:#000080;">?OLDcustomer</span> <span style="color:#000080;">?OLDcustomerCompanyName</span> <span style="color:#000080;">?OLDcustomerCity</span> <span style="color:#000080;">?OLDorder</span> <span style="color:#000080;">?OLDshipCity</span> ){</div>

<div style="margin-left:0.5in;margin-right:0in;"><span style="color:#808080;"><nowiki>##DELETEVALUES(?customer </nowiki>?customerCompanyName ?customerCity ?order ?shipCity )##</span></div>

<div style="margin-left:0.5in;margin-right:0in;">}</div>

<div style="margin-left:0.5in;margin-right:0in;"><span style="color:#808080;"><nowiki>##MAP## operation properties to entity properties</nowiki></span></div>

<div style="margin-left:0.5in;margin-right:0in;"><span style="color:#800080;">'''VALUES'''</span>(<span style="color:#000080;">?predicate</span> <span style="color:#000080;">?property</span>){( <http://northwind.com/model/customer_Order_customerCity> <http://northwind.com/model/customerCity> ) </div>

<div style="margin-left:0.5in;margin-right:0in;">(<http://northwind.com/model/customer_Order_customerCompanyName> <http://northwind.com/model/customerCompanyName>)</div>

<div style="margin-left:0.5in;margin-right:0in;">(<<span style="color:#0000ff;">http://northwind.com/model/customer_Order_shipCity</span>> <http://northwind.com/model/shipCity> ) }</div>

<div style="margin-left:0.5in;margin-right:0in;"><span style="color:#808080;"><nowiki># Declares the predicate and value pair to be updated </nowiki></span></div>

<div style="margin-left:0.5in;margin-right:0in;"><span style="color:#800080;">'''VALUES'''</span>(<span style="color:#000080;">?predicate</span> <span style="color:#000080;">?value</span>){</div>

<div style="margin-left:0.5in;margin-right:0in;"><span style="color:#808080;"><nowiki>##UPDATEPROPERTYVALUES(?predicate </nowiki>?value)##</span></div>

<div style="margin-left:0.5in;margin-right:0in;">} </div>

<div style="margin-left:0.5in;margin-right:0in;"><span style="color:#808080;"><nowiki># Use the same core query graph pattern as the Operation Query to find the URIs of things to be deleted</nowiki></span></div>

<div style="margin-left:0.5in;margin-right:0in;">{ <span style="color:#000080;">?OLDcustomer</span> a <http://northwind.com/model/Customer>.</div>

<div style="margin-left:0.5in;margin-right:0in;"><span style="color:#800080;">'''OPTIONAL'''</span>{ <span style="color:#000080;">?OLDorder</span> <http://northwind.com/model/customer> <span style="color:#000080;">?OLDcustomer</span> . } </div>

<div style="margin-left:0.5in;margin-right:0in;">}</div>

<div style="margin-left:0.5in;margin-right:0in;"><span style="color:#808080;"><nowiki># Find all property statements that need to be deleted</nowiki></span></div>

<div style="margin-left:0.5in;margin-right:0in;">{</div>

<div style="margin-left:1in;margin-right:0in;">{</div>

<div style="margin-left:1.5in;margin-right:0in;"><span style="color:#000080;">?OLDorder</span> <span style="color:#000080;">?property</span> <span style="color:#000080;">?OLDvalue</span> </div>

<div style="margin-left:1.5in;margin-right:0in;"><span style="color:#800080;">'''BIND'''</span>( <span style="color:#000080;">?OLDorder</span> as <span style="color:#000080;">?OLDsubject</span> )</div>

<div style="margin-left:1.5in;margin-right:0in;">}<span style="color:#800080;">'''UNION'''</span>{</div>

<div style="margin-left:1.5in;margin-right:0in;"><span style="color:#000080;">?OLDcustomer</span> <span style="color:#000080;">?property</span> <span style="color:#000080;">?OLDvalue</span></div>

<div style="margin-left:1.5in;margin-right:0in;"><span style="color:#800080;">'''BIND'''</span>( <span style="color:#000080;">?OLDcustomer</span> as <span style="color:#000080;">?OLDsubject</span> )</div>

<div style="margin-left:1.5in;margin-right:0in;">}</div>

<div style="margin-left:1in;margin-right:0in;">}</div>

<div style="margin-left:0in;margin-right:0in;">}</div>
