# PayBox EPayment plugin for Indico 0.97 on Linux (32 bits)

[Jürgen Knödlseder](http://www.cesr.fr/~jurgen/) has developed a PayBox plugin for the CTA collaboration meeting in 2011, used in conjunction with the Toulouse university (Paul Sabatier) administration for conference fee payment. He agreed to put the code into public domain for the Indico community.

_I will need some more time to put this properly into github, but here are the instructions, for the time being._

* Retrieve the CGI binary from PayBox. Install it in a CGI-executable directory of your server.
* Install the python/Indico code under `/MaKaC/plugins/EPayment`.
* Restart web server (Apache, normally).
* Plugin should appear on the e-payment plugins page together with CERNYellowPay, payPal, skipjack, worldPay, 
yellowPay

Integration instructions are [available on the Paybox site](http://www1.paybox.com/espace-integrateur-documentation/manuels/) [[en here](http://www1.paybox.com/espace-integrateur-documentation/manuels/?lang=en)].