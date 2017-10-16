Status: Draft; using [explainer template](https://docs.google.com/document/d/1cJs7GkdQolqOHns9k6v1UjCUb_LqTFVjZM-kc3TbNGI/edit#) to describe pay at the pump use case.

# Problem Statement

* According to a [2016 NACS report](http://www.nacsonline.com/YourBusiness/FuelsCenter/Documents/2016/2016-Retail-Fuels-Report.pdf) the primary reasons (by far) that people choose to purchase fuel from a service station are price and location. Loyalty programs are also important to some consumers.
* Key factors that affect fuel price (such as production costs and faxes) are beyond the scope of W3C's activities. 
* Nonetheless, mobile digital devices offer opportunities to lower other costs by fostering payment method innovation and reducing fraud. Digital devices can also make it possible for vendors to offer enhanced loyalty programs. 
* However, it is not common today to initiate payments at a fuel pump (gas or electricity) from a digital device (phone or the vehicle itself). One reason is the challenge of establishing secure communication between the station and the user's devices. Potential communications channels include local cellular networks, wifi networks, bluetooth, NFC, and QR codes. Depending on the market, specific approaches may be favored.
* Furthermore, friction in the user experience (e.g., being required to download and install an app, or set up an account in advance, or enter payment information manually) may lead customers to fall back to non-digital payments.

# Opportunity

* Leverage the ubiquitous Web platform (including Payment Request API) to lower the cost of distributing software and streamline payments.

# Assumptions

* The user has a browser on a phone, car, or other mobile device that is connected to the Internet.
  * While it is also valuable to explore use cases where the user does not have connectivity, the focus of this document is where users do have connectivity.
* The browser supports Payment Request API.
* The station owner (or their service provider) provides a Web site where the user can identify services (e.g., gas from a particular pump, a car wash, etc.) and make a payment.
* Once the user has selected services and paid (via Payment Request API), the station owner can (remotely) active a pump or other service.
* This use case description does not address receipts; this use case assumes those are managed as they are today.

# The challenge

* Identify secure and low-cost ways to automatically bring up the proper Web page in the user's browser. A variety of mechanisms may be used to make it easy for the user to be presented with a Web page with capabilities enabling the user to purchase fuel. These might include:
  * NFC
  * Bluetooth
  * QR codes
  

