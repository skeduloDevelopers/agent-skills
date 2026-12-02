# Required Fields of Skedulo Standard Objects

GraphQL validates every EQL filter against the schema. On a required (non-null) field,
`Field == null` and `Field != null` fail the whole query with HTTP 400:

```text
Expected a value for a required field but got null
```

Use `== null` / `!= null` only on nullable fields. A required field always has a value, so drop
the null branch: write `Start < ${end}`, not `(Start == null OR Start < ${end})`.

Check a field here when no schema source (the per-tenant schema cache or the GraphQL Schema MCP) is
available. The list holds required scalar fields only; lookup relationships are left out, but their
`*Id` fields are listed.

- Every object also has required `UID`, `CreatedById`, `CreatedDate`, `LastModifiedById` and
  `LastModifiedDate`.
- The GraphQL schema also marks these as non-null, although the docs do not list them as required:
  `Accounts.RequiresWhitelist`, `AccountTags.Category`, `Activities.AllDay`, `Jobs.AutoSchedule`,
  `Locations.RequiresWhitelist`, `ResourceShifts.Start`, `ResourceShifts.End`,
  `ResourceShifts.IsDraft`, `Resources.AutoSchedule`, `Resources.WorkType`,
  `Resources.WorkingFrequency`, `Users.FullPhotoUrl`, `Users.IsManaged`,
  `Users.ResourceWorkingFrequency`, `Users.SeatType`, `Users.SmallPhotoUrl`. `AccountTags.Category`
  and `Activities.AllDay` do not exist on every tenant.
- Custom fields, and standard fields a tenant made required, are not here. Check them in the
  tenant's schema (`GET /custom/fields`, or GraphQL introspection: a `NON_NULL` field type).

| Object | Required fields |
|--------|-----------------|
| AccountResourceScores | AccountId, Blacklisted, ResourceId, Whitelisted |
| AccountTags | AccountId, Required, TagId |
| Accounts | Name |
| Activities | End, Name, Start |
| ActivityResources | ActivityId, ResourceId |
| Attendees | ContactId, JobId, Status |
| Availabilities | Finish, IsAvailable, ResourceId, Start |
| AvailabilityPatternResources | AvailabilityPatternId, ResourceId, Start |
| AvailabilityPatterns | Hash, Name, Pattern |
| AvailabilityTemplateEntries | AvailabilityTemplateId, FinishTime, IsAvailable, StartTime, Weekday |
| AvailabilityTemplateResources | AvailabilityTemplateId, Migrated, ResourceId |
| AvailabilityTemplates | Global, Name |
| ClientAvailabilities | End, IsAvailable, Start |
| ContactTags | ContactId, Required, TagId |
| Contacts | FullName, LastName |
| HolidayRegions | HolidayId, RegionId |
| Holidays | EndDate, Global, Name, StartDate |
| JobAllocations | JobId, Name, ResourceId, Status, TeamLeader |
| JobDependencies | FromAnchor, FromJobId, ToAnchor, ToJobId |
| JobOffers | CreatedByResource, JobId, Status |
| JobProducts | JobId, Name, Qty |
| JobTags | JobId, Required, TagId |
| JobTasks | Completed, JobId, Name, Seq |
| JobTimeConstraints | JobId, Required, Type |
| Jobs | CanBeDeclined, Duration, IsGroupEvent, JobAllocationCount, JobAllocationTimeSource, JobStatus, Locked, Name, RegionId, Timezone |
| LocationResourceScores | Blacklisted, LocationId, ResourceId, Whitelisted |
| Locations | Name |
| Products | IsActive, Name |
| RecordFilters | Description, Expression, Name, ObjectType |
| RecurringSchedules | AckAllJobs, Name |
| Regions | Name, Timezone |
| ResourceJobOffers | JobOfferId, ResourceId, Status |
| ResourceOverrideRegions | RegionId, ResourceOverrideId |
| ResourceOverrides | End, ResourceId, Start |
| ResourceRegions | RegionId, ResourceId |
| ResourceRequirementTags | Required, ResourceRequirementId, TagId |
| ResourceRequirements | JobAllocationCount, JobAllocationTimeSource, JobId, Name, Quantity, Status |
| ResourceShiftBreaks | ResourceShiftId, Start |
| ResourceShiftOffers | ResourceId, ShiftOfferId, Status |
| ResourceShifts | ResourceId, ShiftId |
| ResourceTags | ResourceId, TagId |
| Resources | IsActive, Name, PrimaryRegionId |
| ShiftOfferShifts | ShiftId, ShiftOfferId |
| ShiftOffers | Status |
| ShiftTags | Required, ShiftId, TagId |
| Shifts | Duration, End, IsDraft, Name, Start |
| Tags | Name |
| UserRegions | RegionId, UserId |
| Users | Email, IsActive, LastName, Name |
