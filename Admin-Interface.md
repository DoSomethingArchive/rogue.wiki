### Mocks

#### Rogue Inbox Review

![Rogue Inbox Review](https://lh5.googleusercontent.com/FferJIpTdRJkJygq4cPTwPrDjQjW9CVUsvoOHYrEDWa-1S2ri4yFONQgdVgDwEw48Xq4FTxvpT5FagQ=w2560-h1350-rw)

#### Rogue Single Review

![Rogue Single Review](https://lh3.googleusercontent.com/T2VlJisyjUm4kZOTjoG-7KH-HVNZ9L6QKh9lGyMbGCgdBQ-agU_zF04a0oT2ET8C15T-b_mR17i6GCTc-qUbBJVesyVeNTh1xE_uXIcS_UA819I5fh6TU_PaR--IhkButcK0gHyZNbuoF8cWYKgRO8EwwfwZODrDgoooivEBSH4YzduKQ84UMHpkOy2_Nkcedzs__4S-tVTtTglPqYpyhv0jzZwrbeR9rpRTHmTt_pdX9u0o-lXZ5ww3VgMbzzZLzjURCMTTDDyvFM75t6zvCIAXqN_jZpdgcuQ6EhUmiwMmPfWu1jkllnOKj5z44ShrQV5fGUKiqbz-5LDBW_fN-H1wvT6MJOulfDJhhx94N3aSV5L__TO-hzvqJchNlzFefTRMFvpkcjnC4KW3ta8p-qu6Q41JpyCmVYNSNmVdlpH49WcvS870tuNo25hBc_n5HZAGpCACet1GgWd0faY5M4abNMUugctsOy6GNXqoXqFnCUI8VAilpEopOWe-DE_oneT90opfPGvr4RlGbumpUEiuKxZad0u79jjCIJa018iYpU6r3ye_6aOHzfJ_6yscIbSmNO3e=w2560-h1350)

#### Routes

Routes
Assuming Reportback Inbox Reviewing.
* `/`
  - The homepage of the application. Shows a table for each cause space and lists an overview of each campaign in that cause space and the amount of pending, approved, and rejected items
* `/campaigns/{id}`
  - Campaign overview page
* `/campaigns/{id}/review`
  - Campaign inbox 
* `/signups/{id}`
  - User Signup overview. Instead of a “reportback” overview page. Admins can go to this page to see an specific users signup and review their items.
