## Dbml κώδικας V2

// Use DBML to define your database structure
// Docs: https://dbml.dbdiagram.io/docs

Table "ADOPSE"."Category" {
  "Id" INT [pk, not null, increment]
  "Name" LONGTEXT [not null]
}

Table "ADOPSE"."Difficulty" {
  "Id" INT [not null, increment]
  "Name" VARCHAR(255) [not null]

Indexes {
  (Id, Name) [pk]
}
}

Table "ADOPSE"."Lecturer" {
  "Id" INT [pk, not null, increment]
  "Name" LONGTEXT [not null]
  "Bio" LONGTEXT [not null]
  "Website" LONGTEXT [not null]
  "Email" LONGTEXT [not null]
}

Table "ADOPSE"."ModuleType" {
  "Id" INT [pk, not null, increment]
  "Name" LONGTEXT [not null]
}

Table "ADOPSE"."SubCategory" {
  "Id" INT [pk, not null, increment]
  "Name" LONGTEXT [not null]
  "parentId" INT [not null]

Indexes {
  parentId [name: "IX_SubCategory_parentId"]
}
}

Table "ADOPSE"."Module" {
  "Id" INT [pk, not null, increment]
  "Name" LONGTEXT [not null]
  "Description" LONGTEXT [not null]
  "Created" DATETIME(6) [not null]
  "Completed" DATETIME(6) [not null]
  "LeaderId" INT [not null]
  "GoogleCalendarID" LONGTEXT [not null]
  "Price" INT [not null]
  "Rating" INT [not null]
  "SubCategoryId" INT [not null]
  "DifficultyId" INT [not null]
  "DifficultyName" VARCHAR(255) [not null]
  "ModuleTypeId" INT [not null]

Indexes {
  (DifficultyId, DifficultyName) [name: "IX_Module_DifficultyId_DifficultyName"]
  LeaderId [name: "IX_Module_LeaderId"]
  ModuleTypeId [name: "IX_Module_ModuleTypeId"]
  SubCategoryId [name: "IX_Module_SubCategoryId"]
}
}

Table "ADOPSE"."User" {
  "Id" INT [pk, not null, increment]
  "Username" LONGTEXT [not null]
  "Password" LONGTEXT [not null]
  "Email" LONGTEXT [not null]
  "Role" LONGTEXT [not null]
  "Suspend" tinyint [not null]
}

Table "ADOPSE"."Enrolled" {
  "Id" INT [pk, not null, increment]
  "StudentId" INT [not null]
  "ModuleId" INT [not null]
  "EventId" LONGTEXT [null]

Indexes {
  ModuleId [name: "IX_Enrolled_ModuleId"]
  StudentId [name: "IX_Enrolled_StudentId"]
}
}

Table "ADOPSE"."Event" {
  "Id" INT [pk, not null, increment]
  "GoogleCalendarID" LONGTEXT [not null]
  "ModuleId" INT [not null]
  "Name" LONGTEXT [not null]
  "Details" LONGTEXT [not null]
  "Starts" DATETIME(6) [not null]
  "Ends" DATETIME(6) [null]
  "LastModification" DATETIME(6) [not null]

Indexes {
  ModuleId [name: "IX_Event_ModuleId"]
}
}


Ref "FK_SubCategory_Category_parentId":"ADOPSE"."Category"."Id" < "ADOPSE"."SubCategory"."parentId" [delete: cascade]

Ref "FK_Module_Difficulty_DifficultyId_DifficultyName":"ADOPSE"."Difficulty".("Id", "Name") < "ADOPSE"."Module".("DifficultyId", "DifficultyName") [delete: cascade]

Ref "FK_Module_Lecturer_LeaderId":"ADOPSE"."Lecturer"."Id" < "ADOPSE"."Module"."LeaderId" [delete: cascade]

Ref "FK_Module_ModuleType_ModuleTypeId":"ADOPSE"."ModuleType"."Id" < "ADOPSE"."Module"."ModuleTypeId" [delete: cascade]

Ref "FK_Module_SubCategory_SubCategoryId":"ADOPSE"."SubCategory"."Id" < "ADOPSE"."Module"."SubCategoryId" [delete: cascade]

Ref "FK_Enrolled_Module_ModuleId":"ADOPSE"."Module"."Id" < "ADOPSE"."Enrolled"."ModuleId" [delete: cascade]

Ref "FK_Enrolled_User_StudentId":"ADOPSE"."User"."Id" < "ADOPSE"."Enrolled"."StudentId" [delete: cascade]

Ref "FK_Event_Module_ModuleId":"ADOPSE"."Module"."Id" < "ADOPSE"."Event"."ModuleId" [delete: cascade]