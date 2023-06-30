# Introduction
To protect our hosted zones and external facing urls, we have AWS WAF and Shield. We also have a subscription for the Shield Advanced Service.

The Advanced Service has released a new feature called Automatic Application Layer DDoS Mitigation, that allows the AWS SRT team to create dynamic rules to protect our layer7 against DDoS attacks.

## The issue:
Every time we deploy a new webacl or modify an existing one, the Automatic Application Layer DDoS Mitigation rule gets deleted, or becomes stale.
Terraform does not yet have a resource to deploy the Automatic Application Layer DDoS Mitigation.

## Work Around:
In a nutshell we must reactivate the "Automatic Application Layer DDoS" directly from the console after the creation or modification of a webacl or a rule

## How to do it:
If you need to modify a webacl or a rule you take the following steps:
1. Go on the console, on **WAF & Shield**. On the left panel choose "**AWS Shield**"/ "**Protected resources**"
2. In there you can see the resources that are associated with the webacls.
3. Look on the column "**Automatic application layer DDoS mitigation**". If your webacl associated with the resource is marked as "**Disabled**", skip to step 5.
4. Select the protected resource by looking at the column "**AWS WAF web ACL**" that identifies the webacl you want to make mods against. Click on "**Delete Protections**" and confirm. 
5. Go back to your terraform code and apply the changes you intended for the resource.
6. Terraform will create/modify your webacl/rule.
7. Go to "**AWS Shield**"/ "**Protected resources**". The protected resource you deleted should be back in there, with the new webacl associated with it. Look on the column "**Automatic application layer DDoS mitigation**", as the protection should now shows as "**Disabled**"
8. Click on the Protected resource. You should see the resource, Click on **EDIT**.
9. Under "**Associate web ACL**" choose your webacl you want to attach to.
10. Under "**Automatic application layer DDoS mitigation**" choose **ENABLE**. Choose an Action "**count**" or **Block**". Click NEXT
11. Under "**Configure health check based DDoS detection**" configure health checks (This is optional). Click NEXT.
12. Under "**Create alarms and notifications**", Select or create alarms, if desired. (This is optional). Click NEXT.
13. Under "**Review and configure DDoS mitigation and visibility**" review everything and click on **FINISH CONFIGURATION**.
14. On the left panel choose "**WEB Acls**". select your webacl.
15. On **Rules** you should see an AWS rule in the format "ShieldMitigationRuleGroup_<acc_number><web_acl_id><some_other_unique_id>"
16  On the left panel choose "**AWS Shield**"/ "**Protected resources**". The column "**Automatic application layer DDoS mitigation**" should show the Protection as "**Active with a count/Block Action**".