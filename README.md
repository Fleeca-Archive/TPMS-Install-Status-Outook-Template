# Fleeca TPMS Installation Successful Email Template

An Outlook-compatible HTML email template for notifying customers about successful TPMS (Tire Pressure Monitoring System) installation.

## Overview

This template is designed for fleet management notifications, informing customers that their vehicle's TPMS has been successfully installed and is now connected to the Fleeca Smart TPMS Platform.

## Features

- Responsive Design: Works across email clients including Outlook, Gmail, and webmail
- XHTML 1.0 Transitional: Ensures compatibility with older email clients
- Template Variables: Uses Blade-style syntax ({{$fitment_update->property}}) for dynamic content injection
- Two-Column Layout: Displays vehicle and device details side-by-side on desktop
- Feature Highlights: Showcases key TPMS features (pressure monitoring, temperature, alerts, reports)
- Call-to-Action Buttons: Links to mobile app download and web dashboard

## Structure

index.html - Main email template
assets/ - Icon assets folder (images hosted at https://api-app.fleeca.in)

## Template Variables

| Variable | Description |
|----------|-------------|
| $fitment_update->vehicle | Vehicle number |
| $fitment_update->firmName | Client/fleet name |
| $fitment_update->locationName | Office/location name |
| $fitment_update->vehicle_configuration | TPMS configuration type |
| $fitment_update->code | TPMS serial number |
| $fitment_update->simcode | SIM card number |
| $fitment_update->updated_at | Installation date/time |

## Notes

- All images use absolute URLs for email client compatibility
- Inline CSS is used throughout for maximum email client support
- Primary font: Montserrat, fallback: Arial
