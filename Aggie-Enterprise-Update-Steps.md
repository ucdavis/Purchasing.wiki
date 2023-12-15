Nov 22, 2023 9:00 PM

1.  Disable completing new orders as KFS

2.  Edit OrderTypes where id = KFS, \[PurchaserAssignable\] = 0

3.  //Optional

    a.  Edit OrderTypes, add AE, Aggie Enterprise,
        \[PurchaserAssignable\] = 0 for now.

4. Disable and/or delete the sync job?

Sometime in December:

1.  Take app Offline

2.  Wait 20 minutes, take jobs offline

Scale DB up to S6

3.  Update Data Base:

    a.  Orders: Add

        i.  \[ConsumerTrackingId\]

    b.  Splits Add

        i.  \[Name\]

        ii. \[FinancialSegmentString\]

    c.  WorkgroupAccount:

        i.  Add

            1.  \[Name\]

            2.  \[FinancialSegmentString\]

        ii. Update AccountId to be nullable

    d.  WorkgroupAddresses: Add \[AeLocationCode\]

    e.  WorkgroupVendors:Add

        i.  \[AeSupplierNumber\]

        ii. \[AeSupplierSiteCode\]

    f.  Pending Emails View: Don't update

    g.  \[vOrderHistory\] : update

        i.  select \', \' + isnull(ins.Account, \'\') + isnull(\'\[\' +
            ins.subaccount + \'\]\', \'\') + ISNULL(ins.\[Name\],
            \'\') + ISNULL(\'(\' + ins.FinancialSegmentString + \')\',
            \'\')

    h.  \[udf_GetOrderHistoryForOrderIds\] : update

        i.  select \', \' + isnull(ins.Account, \'\') + isnull(\'\[\' +
            ins.subaccount + \'\]\', \'\') + ISNULL(ins.\[Name\],
            \'\') + ISNULL(\'(\' + ins.FinancialSegmentString + \')\',
            \'\')

4.  Merge Aggie Enterprise PR into master

5.  Deploy master into prod web and jobs

This is probably into the staging slot so test and swap

6.  Modify config settings:

    a.  Add: (Use SIT values for now)

        i.  AggieEnterprise: GraphQlUrl

        ii. AggieEnterprise: ConsumerKey

        iii. AggieEnterprise: ConsumerSecret

        iv. AggieEnterprise: TokenEndpoint

        v.  AggieEnterprise: ScopeEnv : Prod

7.  Start jobs

8.  Start web

9.  Confirm Vendor and other search values are working.

Scale DB back down

10. Inform Admins that they should start updating accounts, vendors, and
    shipping addresses.

Jan 1, 2024 (or whenever we are supposed to do it)

1.  Edit Config values for prod settings:

    i.  AggieEnterprise: GraphQlUrl

    ii. AggieEnterprise: ConsumerKey

    iii. AggieEnterprise: ConsumerSecret

    iv. AggieEnterprise: TokenEndpoint

2.  Edit OrderTypes: Enable AE \[PurchaserAssignable\]= = 1

3.  Have someone validate an AE order.


FYI, DB changes:

https://app.screencast.com/lrN1Wyozq4Mtl


Run System page (Need to update commodities and units, this will deactivate all the old commodities and prepare for new ones to be added/activated from AE:

https://app.screencast.com/9bubdHNeJ7RnY
