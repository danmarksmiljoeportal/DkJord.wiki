# Release 26.3

Release 26.3 adds an optional inclusionDate field to the DKjord location API. It represents the location’s register inclusion date, with the exact date definition agreed by the regions. The value is supplied and maintained by the regional JAR systems; DKjord does not generate it.

The field is returned in location searches and detail responses and can be supplied when creating or updating locations. It is also available as Optagelsesdato in the distributed location and contamination map layers.

When updating a location, integrators must resend the existing inclusion date to preserve it, including during resynchronisation. Omitting the field or sending null clears the stored value. A replacement date should only be sent when JAR intentionally changes it.

The release also improves PDF report accessibility and metadata and corrects inconsistencies in report content. Existing API endpoints and authentication requirements remain unchanged.