GateKeep

- [Rule lab](#lab)
- [AWS commands](#aws)
- [Live traffic](#live)
- [How it works](#how)
- [Why it matters](#why)

Built on Amazon Web Services

# Only trusted IPs get into your AWS cloud.

GateKeep is an IP access control system for AWS. It models how Security Groups, Network ACLs and AWS WAF decide which addresses reach your EC2 instances, and how GuardDuty and Lambda ban attackers automatically.

[Test an IP address](#lab)[Watch live traffic](#live)

**0**requests checked

**0**threats blocked

**0**IPs auto-banned

## Rule lab

Rules run from top to bottom. The first match decides, and anything unmatched is denied. Add your own rules, then test an address.

### Access rules (first match wins)

### Check an IP address

Enter an IPv4 address and select Check IP to see which rule decides.

## Your rules as AWS commands

This list updates as you edit the rules above. Security Groups can only allow traffic, so deny rules are written as Network ACL entries. Replace the sg- and acl- IDs with your own.

```

```

## Live traffic

A simulated stream of requests hits the rules. An address denied 3 times is banned automatically and added to the top of the list.

## How a request is checked on AWS

Select a stage to see what happens there.

Select a stage above.

## Why IP access control matters

Cloud servers are exposed to the internet within minutes of launch. Restricting who can reach them removes most automated attacks before they start.

#### Least privilege

Only office, VPN and partner ranges can reach admin ports like SSH and RDP.

#### Attack surface reduction

Port scans and credential stuffing from unknown ranges are dropped at the edge.

#### Automatic response

Repeat offenders are banned without waiting for an admin to read the logs.

#### Audit trail

Every decision is logged with the rule that caused it, which supports compliance reviews.

AWS services used: VPC, EC2 Security Groups, Network ACLs, AWS WAF, VPC Flow Logs, CloudWatch, GuardDuty, Lambda, IAM.

GateKeep, a cybersecurity project on IP access control for AWS. Educational simulation: all addresses shown are examples.