The world is a very diverse place... every application behaves differently, every user perceives things differently, every phone is different... And that's good - at least for the world. Not so much for software/hardware architects, as they are expected to create things that please as many people as possible with as little effort as possible - a requirement, that in essence contradicts diversity:). In this diverse world it would be great to have some universal slider that would allow the user to set the balance between performance and power consumption, and would do so in an optimal way - both for user and the phone. 

### Probability

It's a good candidate. It's a bounded quantity, so it fits perfectly for a slider ;) What's more, it's dimensionless, so one value (or values derived from it) it can be applied to many different real world quantities. It can be easily measured. 

And the most important of all - it can be easily understood be almost every user. Once we test which delays are acceptable to the user and which are not, we can ask him "How much are you willing to face an unacceptably long delay?" and give him a slider to set somewhere between "never" and "I don't really care" (no numbers!:) to set his desired QoS (quality of service) level, which is nothing but probability:). But he doesn't need to know anything about probability or quality of service - it's in fact a question about his personality and how patient he is. And probably anyone able to use a smartphone is also able to answer that question.

Exact phrasing of the question is to be determined later of course - this was just an example.

"Never" would mean that the user is a rather impatient type and governor has to respond aggressively to user input (like interactive governor with highspeed_freq set to max, high sampling_down_factor and not-so-high target_load). This will of course have some impact on battery life. "I don't really care" will mean it can be lazy with increasing CPU frequency, but lower bound here will be at values, where potential power savings are smaller than potential losses in user experience (probability again:).

Based on that setting and knowledge of each applications' characteristics (which we can also measure) other governor settings can be calculated, so that desired QoS level is provided. This process will be iterative - once the settings are applied, a dedicated application will monitor QoS level and adjust settings if needed.

The tuning application can also provide some visualization of how much power will be saved (compared to "never" setting) depending on slider setting to make it visually more attractive.

### Lag perception measurement

Simple application can be created to measure user's tolerance of lags:

* what delay does not bother user,
* what is completely unacceptable.
* as a bonus information, what delay is acceptable from time to time,

The application would ask user to perform some action (press a button), and after some delay it would present a visual que (like change button color). After that it would ask the user to rate the delay as ok, long but still acceptable or unacceptable. By varying the delay and doing sufficient number of tests, it will derive a function telling us about the probability that delay of given value would be acceptable or unacceptable to the user.

As a side note - this can be made into an entertaining and/or informative cognitive experiment for the user: depending on the order in which delays are presented (increasing, decreasing, random) the test will probably yield different responses - contrary to what most people would expect (or claim).