# Midterm Practical Exam — Variant 12 (Allow-List Network ACLs and an Incident IP Block)

- **Student name: Sam Nangalex**
- **Student ID: e20220253**
- **Learner Lab user name: SAM_NANGALEX**
- **Blocked public IP: 203.95.199.46**
- **Date completed: 12/4/2022**


## 1. VPC and subnets

Created the VPC and subnets for the web and application tiers.

![VPC and subnets](images/01-fw-vpc-subnets.png)

## 2. Web network ACL

Configured the network ACL rules for the web subnet.

![alt text](images/02-fw-web-nacl-rules-1.png)

![alt text](images/02-fw-web-nacl-rules-2.png)

## 3. Application network ACL

Configured the network ACL rules for the application subnet.

![alt text](images/03-fw-app-nacl-rules-1.png)

![alt text](images/03-fw-app-nacl-rules-2.png)
## 4. Verify blocked application traffic

Confirmed that access to application port `8080` was blocked by the network ACL.

![alt text](images/04-app-8080-blocked-1.png)

![alt text](images/04-app-8080-blocked-2.png)

## 5. Verify web-to-application and update traffic

Verified traffic from the web tier to the application tier and confirmed that the instances could reach update services.

![Web to application and updates](images/05-web-to-app-and-updates.png)

## 6. Open the web tier

Opened the web tier in a browser.

![Web tier in browser](images/06-browser-web-tier.png)

## 7. Block an IP address

Added a network ACL rule to block access from my IP address.

![Rule blocking my IP](images/07-block-my-ip-rule.png)

## 8. Compare blocked access with CloudShell

Compared access from the blocked IP with a request made from CloudShell.

![alt text](images/08-blocked-vs-cloudshell-1.png)

![alt text](images/08-blocked-vs-cloudshell-2.png)


