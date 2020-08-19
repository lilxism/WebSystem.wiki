Based on [PM-30](https://youtrack.ipserverone.net/issue/PM-30)

## Free DNS Feature

### Estimated Timeline + Milestones
#### Milestone One 
* Free DNS Hosting
* Standard DNS Hosting


#### Milestone Two 
* Legacy DNS Hosting
* Ordering System Changes and billing related changes

#### Milestone Three 
* Phase 2
* Frontend


#### Soft Launch / Actual Launch Date : 1st October

### Table design
```
* dns_hosting_plan_detail 
  * hpd_hostingType (primary key) - free/standard/premium
  * hpd_recordLimit 
  * hpd_rate - money perday
```
```
* dns_hosting_plan
  * hp_domainName (primary key)
  * hp_hostingType (foreign key hpd_hostingType)
  * hp_status (pending termination, active)
  * hp_totalRecordSet
```
```
* dns_record_set
  * rs_id (primary key)
  * rs_recordType (CNAME, A, AAAA, etc)
  * rs_comments
  * rs_ttl
  * rs_domainName(foreign key hp_domainName)
```
```
* dns_record
  * record_id (primary key)
  * record_disabled 
  * record_recordSetId (foreign key rs_id)
```
### Information
Free DNS Hosting:
* Customer can add up to 4 DNS records (not including SOA or NS) to their zone
* If related domain name does not point at the nameservers, the zone is flagged for termination.
  - While the zone is pending termination, there is no change to the DNS service
* The customer is able to upgrade to Standard/Premium DNS Hosting at any time. This allows the customer to:
  - Add more than 4 DNS records
  - Use special DNS features (coming soon, such as GEOIP/Load Balancing)
* The customer can choose to remove their DNS zone at any time by entering in their account password.
* Secondary users will need the technical role to manage all aspects of the DNS on behalf of their primary customers.

Standard DNS Hosting:

* Virtually the same as Free DNS Hosting, except for:
  - Being able to add more than 4 DNS records
  - Not needing to ensure that their domain is pointed to our nameservers
  - Being able to use special DNS features such as GEOIP or Load Balancing in the future
* Billed once daily at 12 midnight, based on the plan that the customer is on.
* Need to determine if the customer can upgrade or downgrade plans at will.
* If there is insufficient credit to charge, the DNS zone will be "deactivated", by way of backing it up and then removing it from the DNS
* Once the credit has been topped up, the DNS zone will be "reactivated", by way of restoring the backup and re-adding it to the DNS.
  - Customer will be subject to any TTL issues and may have to wait for DNS propagation.
  - If there is a better way to avoid having to wait for DNS propagation, maybe some discussion is needed on this
* If there is no top up after 14 days (based on our SLA), the DNS zone will be "terminated", by way of removing the backup permanently

Legacy DNS Hosting:

* Existing DNS Hosting will need to be migrated to credit-based billing as Legacy DNS Hosting
* There are 85 existing DNS hosting domains - these can probably be migrated to credit-based if they are moved from pdns1 to ns1510.
* There are 60-70 existing DNS hosting subscriptions - most of these should be migrated to credit-based as they exist on ns1510.
* This means that the subscriptions will be discontinued, and whatever credit value left credited to the customer's account
* According to Wendy, this means that the invoice is amended to include the same item, but with a negative amount.
* Legacy DNS Hosting will be labelled as the Standard DNS Hosting plan
* This flat rate is MYR 0.14 per day. (MYR 50 per year / 365 days = MYR 0.136)
* Legacy DNS Hosting type services cannot add special record types like GEOIP to their zones.


Ordering System Changes:

* Premium DNS Hosting (DH01) will be removed from the ordering system
* Customers who purchase domains will be prompted to add the Free DNS Hosting plan, or enter their own nameservers, instead of opting-in for the Premium DNS Hosting

Phase 2:

* modify the ordering system so that the customer can choose to opt in for premium dns, free dns, or use their own nameservers
* allow customer to upgrade their free dns to a premium dns (by way of creating an order and allowing them to pay for it immediately)
* dns hosting suspension, termination

### Information required:

* Ordering system screens are required
* An update to the terms and conditions, and/or the SLA for DNS hosting is probably required
* KB documentation
* Email templates
  - Free DNS Hosting service status change to Pending Termination
  - Actual termination of Free DNS Hosting service
  - Announcement for existing DNS hosting customers
* DNS Hosting Pricing
* Update to the implementation of the special features
* Need to determine how many records our existing customers are using, and that becomes the standard plan


### Endpoints

Portal Endpoints Required:

* Create DNS Hosting Plan - POST - {combinedServiceIdentifier}/dns-hosting/plan - dns.plan.create
* Retrieve DNS Hosting Plan - GET - {combinedServiceIdentifier}/dns-hosting/plan - dns.plan.retrieve
* Upgrade/Downgrade DNS Hosting Plan - PUT - {combinedServiceIdentifier}/dns-hosting/plan - dns.plan.update
* Delete DNS Hosting Plan - DELETE - {combinedServiceIdentifier}/dns-hosting/plan - dns.plan.delete


* Create DNS record - POST - {combinedServiceIdentifier}/dns-hosting/record - dns.record.create
* Retrieve all DNS records - GET - {combinedServiceIdentifier}/dns-hosting/records - dns.record.all
* Modify DNS record - PUT - {combinedServiceIdentifier}/dns-hosting/record/{record_set_id} - dns.record.update
* Delete DNS record - DELETE - {combinedServiceIdentifier}/dns-hosting/record/{record_set_id} - dns.record.delete


### Schedules

Schedulers Required:
* The zone is checked every 3 days to ensure that it's always pointed to our nameservers
  - If the zone is not pointing to the correct nameserver, it is immediately flagged as pending termination
* Every day while the zone is flagged as pending termination, the nameservers will be checked, and if the domain is detected as valid, then the pending termination is cancelled and the zone set back to active. After 14 days, if there is no change to the nameservers, the zone will be removed from the DNS.

### Email Dispatch:
* An announcement to existing DNS hosting customers should be sent out to inform them of the proposed changes. When the announcement is made, the same email can advise customers to point their nameservers to ns1510 instead.
* When the zone is flagged as pending termination, the customer will be sent an email informing them they have to point the domain back to the correct nameservers
* After 14 days, if there is no change to the nameservers, the zone will be removed from the DNS, and an email will be dispatched to the customer informing them of this change

### SQL

```sql
# description of table and purpose
create table `table_name`
(
    `id` int unsigned not null auto_increment primary key,
    `field_one` varchar(255) not null, // field one comment
    `field_two` tinyint(1) not null default 0, // field two comment
    `field_three` text null, // field three comment
    `enterUserId`               VARCHAR(25)  NOT NULL,
    `enterDate`                 datetime     NOT NULL,
    `lastUserId`                VARCHAR(25)  NULL,
    `lastUpdate`                datetime     NULL
)
```