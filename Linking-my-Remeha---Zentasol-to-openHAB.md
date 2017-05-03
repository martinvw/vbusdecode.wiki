# Introduction

When looking for a way to extract data from my Remeha Zentasol, I first ran into commercial solutions which costed over € 100 and where not available for sale in the Netherlands. After that I ran into some abstract sketches for a DIY connector between the Zentasol and a normal serial connection. It kept lingering in the back of my head for months. All I remembered in the end was that the protocol of Zentasol had something to do with RS485. One day when I was shopping on aliexpress.com I searched for it and found for 82 cents, so that was worth a try.

# Setting it up

After some weeks it arrived and when I connected it to my Zentasol and connected to the port I got garbage. But when I switched the two wires, I got a datagram every X seconds. Hooray data. 

# Interpreting data

Next step was interpreting the data, I first tried it myself and then found this abondend project on Googlecode, thanks @andywhite. I still had the problem that I had to found what part of the datagram actually had which meaning. For that I used the configuration of the original Windows software, they contain a bunch of XML's which specificy the meaning of all datagrams. It took me some time to find the correct one but succeeded.

# 