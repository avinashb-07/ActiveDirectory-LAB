# Group Policy Objects Applied


## Restrict Control Panel
- Path: User Configuration - Policies - Administrative Templates - Control Panel
- Setting: Prohibit access to Control Panel = Enabled
- Linked at: Domain level (lab.trial)

## Password Policy
- Path: Computer configuration - Windows Settings - Security Settings - Account Policies
- Setting: Minimum password length = 8
- Linked at: Domain level (lab.trial)

## End Session Timeout
- Path: Computer Configuration - Windows Settings - Security Settings - Local Policies - Security Options
- Setting: Interactive Logon: Machine inactivity limit = 15 minutes
- Linked at: Domain level (lab.trial)

## Remove Specific Desktop Icons
- Path: User Configuration - Administrative Templates - Desktop
- Setting: Hide and disable all items on the desktop = Enabled
- Linked at: Domain level (lab.trial)

## Add Microsoft Outlook to Startup
- Path: User Configuration -  Administrative Templates - System - Logon
- Setting: Run these programs at user logon - Outlook.exe
- Linked at: Domain level (lab.trial)

## Enable Pop-up Blocker
- Path: User Configuration - Administrative Templates - Windows Components - Internet Explorer - Privacy
- Setting: Turn on Pop-up Blocker = Enabled
- Linked at: Domain level (lab.trial)

## Prevent Deleting Browser History
- Path: User Configuration - Administrative Templates - Windows Components - Internet Explorer - Delete Browsing History
- Setting: Disable "Delete browsing history" = Enabled
- Linked at: Domain level (lab.trial)

## Restrict Command Prompt
- Path: User Configuration - Administrative Templates - System
- Setting: Prevent access to the command prompt = Enabled
- Linked at: Domain level (lab.trial)

## Screen Saver Timeout
- Path: User Configuration - Administrative Templates - Control Panel - Personalization
- Setting: Screen saver timeout = 900 seconds(15 minutes)
- Linked at: Domain level (lab.trial)
