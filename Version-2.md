
# Dbml κώδικας V2

// Use DBML to define your database structure <br>
// Docs: https://dbml.dbdiagram.io/docs <br>

`Table "ADOPSE"."Category" {`<br>
  `"Id" INT [pk, not null, increment]`<br>
  `"Name" LONGTEXT [not null]`<br>
`}`<br>
<br>
`Table "ADOPSE"."Difficulty" {`<br>
  `"Id" INT [not null, increment]`<br>
  `"Name" VARCHAR(255) [not null]`<br>
<br>
`Indexes {` <br>
  `(Id, Name) [pk]` <br>
`}` <br>
`}` <br>
<br>
`Table "ADOPSE"."Lecturer" {` <br>
  `"Id" INT [pk, not null, increment]` <br>
  `"Name" LONGTEXT [not null]` <br>
  `"Bio" LONGTEXT [not null]` <br>
  `"Website" LONGTEXT [not null]` <br>
  `"Email" LONGTEXT [not null]` <br>
`}` <br>
<br>
`Table "ADOPSE"."ModuleType" {` <br>
  `"Id" INT [pk, not null, increment]` <br>
  `"Name" LONGTEXT [not null]` <br>
`}` <br>
<br>
`Table "ADOPSE"."SubCategory" {` <br>
  `"Id" INT [pk, not null, increment]` <br>
  `"Name" LONGTEXT [not null]` <br>
  `"parentId" INT [not null]` <br>
<br>
`Indexes {`<br>
  `parentId [name: "IX_SubCategory_parentId"]` <br>
`}` <br>
`}` <br>
<br>
`Table "ADOPSE"."Module" {` <br>
  `"Id" INT [pk, not null, increment]` <br>
  `"Name" LONGTEXT [not null]` <br>
  `"Description" LONGTEXT [not null]` <br>
  `"Created" DATETIME(6) [not null]` <br>
  `"Completed" DATETIME(6) [not null]` <br>
  `"LeaderId" INT [not null]` <br>
  `"GoogleCalendarID" LONGTEXT [not null]` <br>
  `"Price" INT [not null]` <br>
  `"Rating" INT [not null]` <br>
  `"SubCategoryId" INT [not null]` <br>
  `"DifficultyId" INT [not null]` <br>
  `"DifficultyName" VARCHAR(255) [not null]` <br>
  `"ModuleTypeId" INT [not null]` <br>
<br>
`Indexes {` <br>
  `(DifficultyId, DifficultyName) [name: "IX_Module_DifficultyId_DifficultyName"]` <br>
  `LeaderId [name: "IX_Module_LeaderId"]` <br>
  `ModuleTypeId [name: "IX_Module_ModuleTypeId"]` <br>
  `SubCategoryId [name: "IX_Module_SubCategoryId"]` <br>
`}` <br>
`}` <br>
<br>
`Table "ADOPSE"."User" {` <br>
  `"Id" INT [pk, not null, increment]` <br>
  `"Username" LONGTEXT [not null]` <br>
  `"Password" LONGTEXT [not null]` <br>
  `"Email" LONGTEXT [not null]` <br>
  `"Role" LONGTEXT [not null]` <br>
  `"Suspend" tinyint [not null]` <br>
`}` <br>
<br>
`Table "ADOPSE"."Enrolled" {` <br>
  `"Id" INT [pk, not null, increment]` <br>
  `"StudentId" INT [not null]` <br>
  `"ModuleId" INT [not null]` <br>
  `"EventId" LONGTEXT [null]` <br>
<br>
`Indexes {` <br>
  `ModuleId [name: "IX_Enrolled_ModuleId"]` <br>
  `StudentId [name: "IX_Enrolled_StudentId"]` <br>
`}` <br>
`}` <br>
<br>
`Table "ADOPSE"."Event" {` <br>
  `"Id" INT [pk, not null, increment]` <br>
  `"GoogleCalendarID" LONGTEXT [not null]` <br>
  `"ModuleId" INT [not null]` <br>
  `"Name" LONGTEXT [not null]` <br>
  `"Details" LONGTEXT [not null]` <br>
  `"Starts" DATETIME(6) [not null]` <br>
  `"Ends" DATETIME(6) [null]` <br>
  `"LastModification" DATETIME(6) [not null]` <br>
<br>
`Indexes {` <br>
  `ModuleId [name: "IX_Event_ModuleId"]` <br>
`}` <br>
`}` <br>


Ref "FK_SubCategory_Category_parentId":"ADOPSE"."Category"."Id" < "ADOPSE"."SubCategory"."parentId" [delete: cascade] <br>

Ref "FK_Module_Difficulty_DifficultyId_DifficultyName":"ADOPSE"."Difficulty".("Id", "Name") < "ADOPSE"."Module".("DifficultyId", "DifficultyName") [delete: cascade] <br>

Ref "FK_Module_Lecturer_LeaderId":"ADOPSE"."Lecturer"."Id" < "ADOPSE"."Module"."LeaderId" [delete: cascade] <br>

Ref "FK_Module_ModuleType_ModuleTypeId":"ADOPSE"."ModuleType"."Id" < "ADOPSE"."Module"."ModuleTypeId" [delete: cascade] <br>

Ref "FK_Module_SubCategory_SubCategoryId":"ADOPSE"."SubCategory"."Id" < "ADOPSE"."Module"."SubCategoryId" [delete: cascade] <br>

Ref "FK_Enrolled_Module_ModuleId":"ADOPSE"."Module"."Id" < "ADOPSE"."Enrolled"."ModuleId" [delete: cascade] <br>

Ref "FK_Enrolled_User_StudentId":"ADOPSE"."User"."Id" < "ADOPSE"."Enrolled"."StudentId" [delete: cascade] <br>

Ref "FK_Event_Module_ModuleId":"ADOPSE"."Module"."Id" < "ADOPSE"."Event"."ModuleId" [delete: cascade] <br>