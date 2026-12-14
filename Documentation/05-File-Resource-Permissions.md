# File Resource Permissions — Initial NTFS Exercise

## Overview

This exercise uses the existing domain environment to examine group-based resource permissions on DC1. The directory-side AGDLP group nesting and intended permission architecture are documented in the [ADUC and security group administration module](https://github.com/DigiBanham/Active-Directory-DS-Portfolio/blob/main/Documentation/07-ADUC-Administration-and-Resource-Permissions.md#5-group-based-access-control-using-agdlp). This is an initial local-folder exercise, not a completed SMB file server deployment.

## NTFS permission configuration

I created a folder named `Project 1` on DC1 and examined how Active Directory security groups can be assigned NTFS permissions through the folder's Security properties.

The initial permission configuration demonstrates a direct assignment to the [`Recruiters`](https://github.com/DigiBanham/Active-Directory-DS-Portfolio/blob/main/Documentation/07-ADUC-Administration-and-Resource-Permissions.md#4-departmental-security-group-administration) security group, including Read & Execute, List Folder Contents, and Read permissions.

![Configuring group-based NTFS permissions](../Screenshots/Desktop-Experience/User-and-Group-Management/14-Modifying-Group-File-Permissions.png)

*Figure 1. Configuring read-related NTFS permissions for the Recruiters security group.*

To complete the intended AGDLP implementation, the resource permissions should be assigned to `Project 1 Staff` rather than directly to `Recruiters`.

## Outcome and current learning

Direct NTFS assignment to `Recruiters` was demonstrated. The intended AGDLP resource assignment via `Project 1 Staff`, effective-access tests with authorized and unauthorized users, and a dedicated member file server remain unverified or future work. I am currently learning file services and effective permission troubleshooting.
