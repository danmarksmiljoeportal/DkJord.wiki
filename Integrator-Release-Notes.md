# Release 26.3

Release 26.3 adds an optional inclusionDate field to the DKjord location API, maintained by the regional JAR systems. The field is returned in location searches and detail responses and can be supplied when creating or updating locations. It is also available as Optagelsesdato in the distributed location and contamination map layers.

Third-party integrations should support this nullable date/time field. When updating a location, include its existing inclusion date if it should be preserved; omitting the field clears the stored value.

The release also improves PDF report accessibility and metadata and corrects inconsistencies in report content. Existing API endpoints and authentication requirements remain unchanged.