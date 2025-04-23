The Admin site allows municipalities and regions to update their contact information as shown in the soil contamination reports.

You can find the links for the admin site on the different environments on [this page](https://github.com/danmarksmiljoeportal/DkJord/wiki).

When logging in, it will test that you have the necessary access. If you do, you will get access to a page where you can update the contact information for your authority.

The checks it will make are:

Your organization code must exist as a region code or municipality code in the database for:
- Claim type: http://www.miljoeportal.dk/organizationNumber

You will also need the role **miljoe_jordforurening_attest_kontaktinfo** before you can edit your organizations information for:
- Claim type: http://www.miljoeportal.dk/roles

Finally, the following other claim types with values should exist in your token:
- Claim type: http://www.miljoeportal.dk/givenName
- Claim type: http://www.miljoeportal.dk/userPrincipalName
- Claim type: urn:oid:2.5.4.4

Other claim types that should also exist in your token.
<img width="897" alt="image" src="https://github.com/danmarksmiljoeportal/DkJord/assets/33823923/ea8d1db6-59d3-40c0-a6a5-c244917892db">
