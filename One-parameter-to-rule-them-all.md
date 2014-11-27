### Work in progress...

The world is a very diverse place... every application behaves differently, every user perceives things differently, every phone is different... And that's good - at least for the world. Not so much for software/hardware architects, as they are expected to create things that please as many people as possible. In this diverse world it would be great to have some universal slider that would allow the user to set the balance between performance and power consumption, and would do so in an optimal way - both for user and the phone. 

### Probability

It's a good candidate. It's a bounded quantity, so it fits perfectly for a slider ;) What's more, it's dimensionless, so one value (or values derived from it) it can be applied to many different real world quantities. It can be easily measured.

### Lag perception measurement

Simple application can be created to measure user's tolerance of lags:

* what delay does not bother user,
* what delay is acceptable from time to time,
* what is completely unacceptable.

The application would ask user to perform some action (press a button), and after some delay it would present a visual que (change button color). After that it would ask the user to evaluate the delay as ok, acceptable or unacceptable. By changing the delay and doing sufficient number of tests, it will derive a function telling us about the probability that delay of given value would be acceptable or unacceptable to the user.
