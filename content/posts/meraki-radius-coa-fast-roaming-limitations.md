---
title: "When RADIUS CoA Breaks Fast Roaming: Understanding the Impact on Cisco Meraki Wireless"
date: 2027-02-14
draft: false
categories: ["incident", "architecture"]
tags:
  - cisco-meraki
  - enterprise-wireless
  - wireless-networking
  - radius
  - radius-coa
  - cisco-ise
  - 802-11r
  - network-engineering
  - troubleshooting
summary: "How an authentication configuration change can affect wireless mobility, real-time applications and the end-user experience."
description: "Understand how RADIUS Change of Authorization affects fast roaming on Cisco Meraki wireless networks, the MR33 firmware limitation, and the operational impact on enterprise users."
cover:
  image: "images/covers/meraki-radius-coa-fast-roaming-limitations.png"
  alt: "A client roams from AP1 to AP2 and needs a full EAP authentication again under Meraki legacy CoA"
---

## Introduction

In enterprise wireless environments, authentication and roaming are two fundamental components of the user experience.

Network administrators often need to introduce additional security controls, such as RADIUS Change of Authorization (CoA), to dynamically update user permissions, enforce security policies or terminate authenticated sessions.

However, enabling a security feature can sometimes introduce an unexpected trade-off.

On Cisco Meraki wireless networks, enabling RADIUS CoA under the legacy implementation affects fast-roaming mechanisms, including PMKSA caching, Opportunistic Key Caching (OKC) and IEEE 802.11r.

This becomes particularly important in environments where users rely on continuous wireless connectivity, such as contact centres, healthcare facilities, warehouses and large corporate offices.

Let's understand why this happens and what it means for the business.

## 1. Understanding RADIUS Change of Authorization (CoA)

RADIUS CoA allows an authentication server, such as Cisco Identity Services Engine (ISE), to modify an existing client's authorization or terminate its session without waiting for the client to reconnect and authenticate again.

For example, imagine an employee connected to the corporate wireless network.

Initially, the user receives standard network access. Later, Cisco ISE determines that the user's security posture has changed or that a different authorization policy must be applied.

Instead of waiting for the user to disconnect and reconnect, ISE can initiate a CoA request to trigger an authorization update or disconnect the session.

Typical use cases include:

- Dynamic authorization policy changes.
- Security posture reassessment.
- User access revocation.
- Guest and BYOD access control.
- Dynamic enforcement of network access policies.

CoA is therefore an important capability in environments where network access must respond dynamically to security and identity events.

## 2. Understanding Fast Roaming

Before looking at the limitation, we need to understand what happens when a wireless client moves between access points.

Imagine an employee connected to AP1 who walks towards another office area covered by AP2.

The wireless client must transition from AP1 to AP2 while maintaining network connectivity.

Without optimized roaming mechanisms, the client may need to perform a complete authentication exchange again.

This can introduce additional latency and temporary connectivity interruptions.

Several technologies are designed to reduce this overhead.

### PMKSA Caching

Pairwise Master Key Security Association (PMKSA) caching allows previously established security information to be reused when a client reconnects to an access point where it has already established a security association.

This avoids repeating the complete EAP authentication exchange in applicable roaming scenarios.

### Opportunistic Key Caching (OKC)

OKC allows supported clients and access points to reuse key information across access points within the wireless infrastructure.

Instead of performing a complete authentication exchange at every transition, the client can use previously established key information.

OKC is particularly relevant to supported Windows and Android devices.

### IEEE 802.11r – Fast BSS Transition

IEEE 802.11r introduces a standardized mechanism called Fast BSS Transition (FT).

It reduces the authentication overhead when a wireless client moves between access points within the same mobility domain.

This is especially valuable for applications sensitive to latency and interruptions, including VoIP and real-time communications.

**The objective of all three mechanisms is similar: reduce the time required for a wireless client to transition between access points.**

## 3. Why Does RADIUS CoA Conflict With Fast Roaming?

This is where the interesting part begins.

According to Cisco Meraki's documentation, the legacy CoA implementation disables PMKSA caching, OKC and 802.11r on SSIDs configured for CoA.

Why?

The issue is related to maintaining the correct association between the wireless client, its RADIUS session and the access point currently handling the client.

Consider the following scenario:

1. A client initially connects to AP1.
2. AP1 authenticates the client through the RADIUS server.
3. The client receives its authorization policy.
4. The client moves to AP2 using fast roaming.
5. The original RADIUS authentication session remains associated with the initial access point.
6. ISE subsequently sends a CoA request targeting the original session.

If the client is no longer connected to AP1, the original access point may no longer be in a position to process the authorization change for that client.

This creates a challenge: the RADIUS server needs to ensure that the CoA request reaches the access point currently handling the client.

Under the legacy implementation, Meraki addresses this by disabling the fast-roaming mechanisms and requiring a full EAP authentication on each association.

This allows the RADIUS server to maintain the correct association between the authentication session and the access point.

In other words, the legacy implementation prioritizes reliable CoA session handling over optimized roaming.

## 4. What Does This Mean for End Users?

The technical limitation becomes a business concern when wireless clients move between access points while running applications that require continuous connectivity.

Let's consider a contact centre environment.

An agent is connected to the corporate wireless network using a wireless headset and a softphone application.

While handling a customer call, the agent moves from one office area to another.

The client transitions from AP1 to AP2.

With fast roaming enabled, the authentication overhead is reduced, helping minimize the interruption during this transition.

However, if fast roaming is disabled, the client may need to perform a full EAP authentication again.

This can introduce additional delay and potentially affect active applications.

### Potential operational impacts

| Area | Potential impact |
|---|---|
| VoIP and softphones | Audio interruptions, increased latency or potentially dropped calls |
| Contact centre agents | Disruption to active customer conversations |
| Microsoft Teams / Jabber | Temporary media interruptions during roaming |
| Corporate applications | Temporary connectivity loss or application timeouts |
| Mobile devices | Longer reconnection times when moving between coverage areas |
| Stationary users | Generally limited direct impact from the roaming change |

It is important to understand that these are potential impacts, not guaranteed outcomes.

The actual experience depends on several factors, including:

- Wireless client capabilities.
- AP coverage overlap and RF design.
- RADIUS authentication response times.
- EAP method and authentication infrastructure.
- Application timeout and recovery behaviour.
- Client roaming decisions.

A poorly optimized wireless deployment can make the impact more noticeable.

## 5. The Good News: Meraki Introduced a New Implementation

The legacy limitation is not universal across all Meraki firmware versions.

Cisco Meraki introduced support for CoA alongside fast roaming starting with MR 32.1.X.

The newer implementation changes how the access point handles roaming-related RADIUS information.

When a client roams to another access point, the roam-to AP can send updated information through RADIUS accounting messages.

This allows the RADIUS infrastructure to maintain the necessary association with the access point currently handling the client.

However, this functionality has specific requirements:

| Requirement | Condition |
|---|---|
| Meraki firmware | MR 32.1.X or later |
| Cisco ISE | Version 3.3.0.430 Patch 5 or later |
| SSID authentication | WPA2-Enterprise |
| SSID configuration | Bridge mode |
| Fast roaming | Supported, including 802.11r |

This is an important development because it allows organizations to benefit from dynamic authorization while retaining fast-roaming functionality, provided the documented requirements are met.

## 6. The Hardware Lifecycle Problem: Cisco Meraki MR33

Let's apply this limitation to a real-world infrastructure scenario.

This is the environment I was working with:

- Access Points: Cisco Meraki MR33.
- Current firmware: MR 30.7.1.
- Authentication: RADIUS / 802.1X.
- Requirement: Enable RADIUS CoA while preserving fast roaming.

At first glance, upgrading the firmware might seem like the obvious solution.

Unfortunately, this is not possible with the MR33.

According to Cisco Meraki's official firmware restrictions documentation, the MR33 is restricted to the MR30.x firmware branch and cannot be upgraded to MR31.1.X or later.

Consequently, the MR33 cannot benefit from the newer MR32.1.X CoA and fast-roaming implementation.

There is another important lifecycle consideration.

Cisco Meraki officially ended support for the MR33 on July 21, 2026.

This means the limitation is not simply a configuration issue. It is also a hardware lifecycle concern.

Organizations still operating MR33 access points need to consider the implications of maintaining infrastructure that cannot benefit from newer wireless capabilities.

## 7. What Are the Available Options?

When facing this limitation, there are two main approaches.

### Option A – Enable CoA on the Existing Infrastructure

Organizations can enable CoA using the legacy implementation.

Advantages:
- Dynamic authorization capabilities become available.
- Existing access points can remain in service.
- No immediate hardware investment is required.

Disadvantages:
- PMKSA caching and OKC are disabled.
- 802.11r is disabled.
- Wireless clients may experience longer authentication times when roaming.
- Real-time applications may be affected.

This approach may be acceptable in environments where users are predominantly stationary and roaming performance is not critical.

However, it should be tested before production implementation.

### Option B – Plan a Wireless Hardware Refresh

Replace the MR33 access points with a supported Meraki platform capable of running the newer firmware.

Advantages:
- Access to newer wireless capabilities.
- Support for CoA alongside fast roaming, subject to the required ISE and SSID configuration.
- Better alignment with the vendor's supported product lifecycle.

Disadvantages:
- Hardware investment.
- Deployment and migration effort.
- Potential changes to the wireless design.
- Testing and validation requirements.

For environments heavily dependent on wireless voice and mobile users, this is the option worth evaluating.

## 8. How Should a Network Team Lead Approach This Change?

This scenario highlights an important aspect of infrastructure management.

A configuration change should never be evaluated solely by whether it can be implemented technically.

It must also be evaluated against its operational consequences.

Before approving a CoA implementation, I would recommend the following:

**1. Understand the business requirement**

Determine why CoA is required and what security or operational problem it is expected to solve.

**2. Identify affected users and applications**

Establish whether the SSID is used by stationary employees, mobile users, contact centre agents or wireless voice devices.

**3. Validate hardware and firmware compatibility**

Check the Meraki access point models, firmware restrictions and available functionality.

**4. Review the authentication infrastructure**

Validate Cisco ISE compatibility, RADIUS accounting configuration and the required SSID settings.

**5. Perform a controlled test**

Test roaming between multiple APs while monitoring authentication times, RADIUS exchanges, client connectivity and active voice sessions.

**6. Evaluate the business impact**

Compare the security benefits of enabling CoA against the potential degradation of the wireless user experience.

The objective is not simply to enable a feature. It is to introduce the feature without creating an operational problem elsewhere.

## Conclusion

RADIUS CoA and fast roaming address two different but equally important enterprise requirements.

CoA improves dynamic access control and security enforcement, while fast roaming helps maintain a seamless wireless experience for mobile users.

The legacy Meraki implementation creates a trade-off between these capabilities. However, newer firmware provides an updated integration that allows both to coexist under specific requirements.

The MR33 illustrates why hardware lifecycle management is important: even when a vendor introduces a technical solution, older hardware may prevent an organization from benefiting from it.

**The key takeaway: Before introducing a new security capability into an enterprise wireless environment, understand what existing functionality it may affect, who depends on that functionality, and whether the current infrastructure can support a better implementation.**

A successful network change is not just one that works technically. It is one that delivers the intended benefit without introducing an unacceptable impact on the business.

---

## Official Cisco Meraki References

1. [Change of Authorization with RADIUS (CoA) on MR Access Points](https://documentation.meraki.com/Wireless/Design_and_Configure/Configuration_Guides/Encryption_and_Authentication/Change_of_Authorization_with_RADIUS_%28CoA%29_on_MR_Access_Points)

2. [Cisco Meraki MR Firmware Restrictions Overview and FAQ](https://documentation.meraki.com/Wireless/Product_Information/Compatibility_and_Firmware/Cisco_Meraki_MR_Firmware_Restrictions_Overview_and_FAQ)

3. [Roaming Technologies](https://documentation.meraki.com/Wireless/Design_and_Configure/Architecture_and_Best_Practices/Roaming_Technologies)

4. [Pairwise Master Key and Opportunistic Key Caching (PMK and OKC)](https://documentation.meraki.com/Wireless/Design_and_Configure/Architecture_and_Best_Practices/Pairwise_Master_Key_and_Opportunistic_Key_Caching_-_PMK_and_OKC)

5. [Meraki End-of-Life Products and Dates](https://documentation.meraki.com/Platform_Management/Product_Information/End-of-Life_Notices/Meraki_End-of-Life_%28EOL%29_Products_and_Dates)

*Technical note: This article describes the documented Meraki CoA behaviour and the MR33/MR30.x scenario. Actual client impact must be validated against the deployed SSID, authentication method, RADIUS configuration and wireless client population.*