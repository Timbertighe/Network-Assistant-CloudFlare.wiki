# CloudFlare Plugin Changelog
## General
    Moved this into its own repository

## Issue #1 (April 2023)
    Can't write two IP addresses to SQL (one is IPv6, the other is IPv4)
    Updated the SQL field to nvarchar(max)
    Split the source string into a list of IP addresses

## Generic bug fix
    Fixed a bug with timestamps, and extracting fields from webhooks
    

## Pre-Repository move
### Bug fixes
    Fixed a bug where timestamps couldn't be extracted


## 0.x
### Webhook Handling
    Better handling of fields in the webhook
    Restructured the class for better code flow
    Better handling of unknown or missing fields in the webhook
    
### SQL
    Added an SQL creation script
    Added SQL logging of events
    
### Bug Fixes
    Fixed a bug with timestamp handling


## 0.x
### General Improvements
    Improved message colouring in Teams
    Reformatted timestamps to be simpler, and in the local timezone
    Added handling for more webhook formats
    

## 0.x
### Initial Creation
    A new plugin
    Very simple for now; This will grow as we learn more about CloudFlare alerts
    
