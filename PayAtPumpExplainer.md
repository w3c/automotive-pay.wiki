Status: Draft; using [explainer template](https://docs.google.com/document/d/1cJs7GkdQolqOHns9k6v1UjCUb_LqTFVjZM-kc3TbNGI/edit#) to describe pay at the pump use case.

# Problem Statement

* According to a [2016 NACS report](http://www.nacsonline.com/YourBusiness/FuelsCenter/Documents/2016/2016-Retail-Fuels-Report.pdf) the primary reasons people choose to purchase fuel from a service station (gas or electricity) are price and location. Loyalty programs are also important to some consumers.
* Key factors that affect fuel price (such as production costs and faxes) are beyond the scope of W3C's activities. 
* Nonetheless, mobile digital devices offer opportunities to lower costs by fostering payment method innovation and reducing fraud. Digital devices can also make it possible for vendors to offer enhanced loyalty programs. 
* However, it is not common today to initiate payments at a fuel pump (gas or electricity) from a digital device (phone or the vehicle itself). One reason is the challenge of establishing secure communication between the station and the user's devices. Costly fuel station hardware upgrades create obstacles to innovation. Communications channels include local networks, bluetooth, NFC, and QR codes. Depending on the market, specific approaches may be favored.
* Furthermore, friction in the user experience (e.g., being required to download and install an app, or set up an account in advance, or enter payment information manually) may lead customers to fall back to non-digital payments.

# Assumptions

* The fuel delivery system can be activated remotely (by the owner).
* The user has a browser on a phone, car, or other mobile device that is connected to the Internet.
* The browser supports Payment Request API.
* A variety of mechanisms may be used to make it easy for the user to be presented with a Web page with capabilities enabling the user to purchase fuel. These might include:
  * NFC
  * Bluetooth
  * QR codes
  

