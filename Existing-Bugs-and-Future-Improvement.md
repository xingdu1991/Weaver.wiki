## Bugs need to be fixed and some improvement in near future: 
**1. Sort events by time<br/>**
* &emsp;We need to add the functions that enables the events to be sorted by time, with the latest events on top. <br/>
* &emsp;We want outdated news disappear on the pages, as it's an instant news network, we don't need outdated news.<br/>

**2. Add or remove going and saved events <br/>**
* Now we are working on adding the events we are interested in or we will attend(going/saved events), We want to feel free to store or remove the events on the pages of going events and saved events in the future. Part of the functions are working well and we've successfully store data in database, while there are still some problems in displaying the selected events on pages.<br/>

**3. Upload images <br/>**
* We have successfully uploaded images in profile page, but we are still working on how to store images in database.<br/>

**4. Email Verification<br/>**
* We will implement Email Verification to complete registration and login system.<br/>

**5. Live Broadcast（optional）<br/>**
Remotely live videos for audiences who could not attend.

**6. Optimize UI Interface<br/>**
Improve user-interface to make it compatible with multiple platforms.

## How do we scale after launch
* Caching: As the number of events grows up, event list (the main tab) loading speed will be optimized by caching, while personalized event list will take more time to fetch from the database. 
* Load balancing: We will build a network of multiple servers of same code and access to same data, some frontend parts will be thrown behind the load balancer to ensure that workload is distributed evenly by the load balancer. 
* Database sharding, denormalization, and NoSQL: As user number grows, we need to partition data across machines. We will also add redundant information to speed up reads or use NoSQL which is designed to scale better.
