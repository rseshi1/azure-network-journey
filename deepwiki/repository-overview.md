# Repository Overview

> _Auto-generated DeepWiki. Derived from static analysis of the repository at the referenced commit. Verify against source before relying on operational details._

**Repository:** [`rseshi1/azure-network-journey`](https://github.com/rseshi1/azure-network-journey)  
**Default branch:** `main`  
**Generated:** 2026-06-25 01:18 UTC

## Executive summary

`azure-network-journey` is a **markdown project**. Based on static analysis of the codebase, it
implements Markdown logic. This page summarizes *what* the repository does, *why* it exists, and its
*major components*.

- **What it does:** Implements markdown logic.
- **Why it exists:** Inferred from repository contents and the README (see
  excerpt below). This is a derived statement — confirm with the maintainers.
- **Major components:** 1 top-level component(s); see
  [Code Structure](code-structure.md).

## Business capabilities

- Capture documentation/reference material (no executable application code detected).

## Technology stack

| Layer | Detected technologies |
| --- | --- |
| Languages | Markdown |

## Major components

| Component (top-level dir) | Files |
| --- | --- |
| `images` | 27 |

## README (`README.md`) excerpt

# A Journey through Azure Networking

# Updates
* 1/8/2025 - Small fixes to diagrams
* 1/7/2025 - v2 hub and spoke diagrams


## Overview
Organizations often begin the cloud journey with simple requirements. These requirements grow as an organization scales, matures, and migrates critical data and workloads. As more requirements are introduced, the architecture of the an organization's cloud deployment becomes more complex.

This repository contains a collection of core networking patterns starting from basic to advanced. The goal is to assist customers with picking the right pattern for their stage of the journey. Each pattern includes a summary, benefits and considerations, and diagrams providing examples of the patterns and what the route tables could look like.

For the purposes of this repository, north and south traffic is traffic ingressing or egressing to the Internet. East and west is traffic ingressing or egressing between on-premises and Azure or between workloads running in different virtual networks in Azure.

Most third-party firewalls have three interfaces: a public interface (with routes to the Internet), a private interface, and a management interface. These diagrams focus on the routing for the private interface. Routing for the management and public interfaces are best sourced from the 3rd-party documentation. Below is an example of common hub and spoke design.

![visual](images/hubvnetlayout.svg)

For detail on the traffic flows of the more complex network architectures listed here, reference [this repository](https://github.com/mattfeltonma/azure-networking-patterns).

## Sections
###  General
* [Single Virtual Network and Single Subnet](#single-vnet-and-single-subnet)
* [Single Virtual Network and Multiple Subnets](#single-vnet-and-multiple-subnets)
* [Single Virtual Network and On-Premises Connectivity with S2S VPN](#single-vnet-and-on-premises-connectivity-vpn)
* [Single Virtual Network and On-Premises Connectivity with ExpressRoute](#single-vnet-and-on-premises-connectivity-expressroute)

### Hub and Spoke
* [Hub And Spoke With On-Premises Connectivity Using VPN](#hub-and-spoke-with-on-premises-connectivity-using-vpn)
* [Hub and Spoke With a Flat Network and Forced Tunneling VPN](#hub-and-spoke-with-a-flat-network-and-forced-tunneling-vpn)
* [Hub and Spoke With a Flat Network and Forced Tunneling ExpressRoute](#hub-and-spoke-with-a-flat-network-and-forced-tunneling-expressroute)
* [Hub and Spoke With East and West Firewall and Forced Tunneling](#hub-and-spoke-with-east-and-west-firewall-and-forced-tunneling)
* [Hub and Spoke With Single Firewall For North South East West](#hub-and-spoke-with-single-firewall-for-north-south-east-west)
* [Hub and Spoke With Dedicated North and South Firewall and Dedicated East and West Firewall](#hub-and-spoke-with-dedicated-north-and-south-firewall-and-dedicated-east-and-west-firewall)
* [Multiple Region Hub And Spoke With Forced Tunneling And No Firewall](#multiple-region-hub-and-spoke-with-forced-tunneling-and-no-firewall)
* [Multiple Region Hub And Spoke With Forced Tunneling And No Firewall With ExpressRoute Bowtie](#multiple-region-hub-and-spoke-with-forced-tunneling-and-no-firewall-with-expressroute-bowtie)
* [Multiple Region Hub And Spoke With Forced Tunneling and East West Firewall And No Global Peering](#multiple-region-hub-and-spoke-with-forced-tunneling-and-east-west-firewall-and-no-global-peering)
* [Multiple Region Hub And Spoke With Forced Tunneling and East West Firewall And With Global Peering](#multiple-region-hub-and-spoke-with-forced-tunneling-and-east-west-firewall-and-with-global-peering)
* [Multiple Region Hub And Spoke With North South East West Firewall And With Global Peering](#multiple-region-hub-and-spoke-with-north-south-east-west-firewall-and-with-global-peering)

### Virtual WAN
* [Single region VWAN hub](#vwan---single-region-vwan-hub)
* [Single region VWAN hub with single branch](#vwan---single-region-vwan-hub-with-single-branch)
* [Singl

_…(truncated; see full README)_

