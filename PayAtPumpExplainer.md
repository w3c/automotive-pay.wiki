Status: Draft; using [explainer template](https://docs.google.com/document/d/1cJs7GkdQolqOHns9k6v1UjCUb_LqTFVjZM-kc3TbNGI/edit#) to describe pay at the pump use case.

# Problem Statement

* According to a [2016 NACS report](http://www.nacsonline.com/YourBusiness/FuelsCenter/Documents/2016/2016-Retail-Fuels-Report.pdf) the primary reasons (by far) that people choose to purchase fuel from a service station are price and location. Loyalty programs are also important to some consumers.
* While key factors that affect fuel price (such as production costs and taxes) are beyond the scope of W3C's activities, mobile digital devices offer opportunities to lower other costs by fostering payment method innovation and reducing fraud. Digital devices can also make it possible for vendors to offer enhanced loyalty programs. 
* However, it is not common today to initiate payments at a fuel pump (gas or electricity) from a digital device (phone or the vehicle itself). One reason is the challenge of establishing secure communication between the station and the user's devices.
* Fraud is a problem at service stations; the expense of installing chip readers has slowed the deployment of more secure card payments.
* Furthermore, friction in the user experience (e.g., being required to download and install an app, or set up an account in advance, or enter payment information manually) may lead customers to fall back to non-digital payments.
* @@Mention regulatory issues here? E.g., user interaction only possible when car is not in motion.

# Opportunity

* Leverage the ubiquitous Web platform (including Payment Request API) to lower the cost of distributing software to collect payment at fuel stations, and streamlining secure payment for customers.
* The ability to provide faster service and reduce forecourt congestion. Basically it eliminates the queue in the shop/kiosk by proving a “Till” in every vehicle/customers pocket. Pay at pump by mobile phone increases throughput by as much as 12% in recent studies (more on highly congested sites with high number of MP users). This is conservative because only a fraction of people uses the MP application currently. So a massive benefit for the motorist is faster service and the Retailer gets higher throughput. 
* Opportunity to simplify forecourt through elimination of OPTs

# Challenge

* Identify secure and low-cost ways to automatically bring up the proper Web page in the user's browser.  Potential communications channels include cellular networks, local wifi networks, bluetooth, NFC, and QR codes. Depending on the market, specific approaches may be favored. Manual URL entry, bookmarking, and search engines are available but not optimal.

# Assumptions

* No previous relationship between customer and station owner is required (though, of course, one might exist).
* No previous relationship between merchant and app provider is required (though, of course, one might exist).
* No native mobile app is required. However, if the browser supports third party payment apps in the Payment Request API implementation, then native mobile apps may be used to make payments.

# Requirements / Prerequisites

* The user has internet connectivity.
  * While it is also valuable to explore use cases where the user does not have connectivity, the focus of this document is where users do have connectivity.
* The user has a browser (on phone, car, or other mobile device) that supports Payment Request API.
* The station owner (or their service provider) provides a Web site where the user chooses services (e.g., by selecting a type of fuel from a particular pump, choosing to get a car wash, etc.) and makes a payment. The Web site can be hosted anywhere.
* Once the user has selected services and paid (via Payment Request API), the station owner can (remotely) active a pump or other service. The device may be unattended.

# Not addressed by this use case
* Receipts; this use case assumes those are managed as they are today.
* Payments in advance; this probably could be addressed with a different flow description but similar communications approaches. 
* Loyalty programs; this use case assumes that the user does not have to have an account to purchase fuel. However, the flow would be very similar if the user does have an account an logs in prior to the purchase.
* Payment for convenience store items at the same time as fuel purchase; that too might be addressable and might offer additional security (e.g., secured and monitored hardware).

# Flow Diagrams

* [Initiation based on user device location](http://www.plantuml.com/plantuml/proxy?fmt=svg&amp;src=https://raw.githubusercontent.com/w3c/automotive-pay/gh-pages/flows/geolocation.pml).
* [Initiation based on local device data](http://www.plantuml.com/plantuml/proxy?fmt=svg&amp;src=https://raw.githubusercontent.com/w3c/automotive-pay/gh-pages/flows/ble.pml). 
  * Note: Bluetooth version has [physical Web](https://google.github.io/physical-web/) API in mind.

# Fraud Mitigation 

* The user device initiation scenario (based on user location) avoids local device integrity issues.
* In either flow, geolocation in conjunction with service databases (e.g., "there is no service station with that origin in your neighborhood") can be used in risk assessment. Cross-checking local device information with service databases might take place at different times (e.g., the mobile device only displays broadcast URLs that are known in a database, or the browser or third party payment app validate once displayed, or both).
* Browsers may contribute to fraud mitigation through verification of URLs.
* If the browser is aware that this is a payment in a physical location, it may invoke additional relevant security measures. The browser might be aware through OS features or by asking the user. It may not be useful to add a parameter to Payment Request API for this purpose due to unreliability in case of fraud.
* Strong authentication should help reduce fraud and also help with conformance to regulatory requirements (e.g., related to customer age).
* OEMs may have partnerships with some merchants, and can increase security through a merchant onboarding process. In this case, OEMs will also want to account for situations where users wish to get fuel from merchants that are not yet OEM partners.
* Should URLs be opaque or dynamic for fraud reduction?

# Potentially related use cases
* Parking 
* Drive-through restaurants

# Previous discussion
* See [early discussion](https://www.w3.org/Payments/IG/wiki/Automotive/UseCase_PayAtPump)