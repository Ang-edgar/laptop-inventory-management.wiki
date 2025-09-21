## Features
Laptop Management
Add laptops with specs (CPU, RAM, storage, OS, notes)
Track purchase price, selling price, and fees
Automatic profit calculations
Search through your inventory
Mark laptops as sold or available
## Image Support
Upload multiple photos per laptop
Set one as the primary image
Images stored in database (works across different computers)
Thumbnail view in the main list
Click images to view full size
## Spare Parts Tracking
Keep track of RAM and storage components
Support for different types: DDR3/DDR4 RAM, various SSD/HDD formats
Link spare parts to laptops you've upgraded
See which laptops have extra components installed
## Bulk Actions
Select multiple laptops at once
Delete several laptops together
Duplicate entries (creates copies with new IDs)
Selection checkboxes positioned on the right side
## Sales Management
Move sold laptops to a separate "completed sales" section
Track when items were sold
View total profits and sales figures
Can move items back to inventory if needed
## Technical Stuff
### Database
Uses SQLite database
Images stored as binary data (more reliable than file paths)
Proper relationships between laptops and spare parts
## Interface
Clean, professional look
Sidebar navigation
Works well on different screen sizes
Uses FontAwesome icons
## Deployment
Runs in Docker containers
Data persists between restarts
Easy to set up and run