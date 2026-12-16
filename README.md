# selfdriving.bike

Waymo, Zoox and other self-driving vehicles are very popular and common these days (in SF anyway); however, a readily available self-driving e-bike doesn't exist!
Of course, there's no apparent need for such a device: it can't fit multiple people, is not viable for commercialization, can't transport much, and usually there's no
issues with you driving yourself. However, it makes for a cool engineering challenge!

[In fact, Google had an April Fools joke about 10 years ago about such an e-bike](https://mashable.com/video/google-self-driving-bicycles), and this [has actually been
achieved in a basic form by Hauwei engineer Zhihui Jun](https://consumer.huawei.com/ph/community/details/topicId-137806/). However,
this was quite limited in compute and capabilities (being only 16 TOPS) and seemed to go quite slow in speed.

The goals here will be:
- use relatively cheap hardware and 3D printed parts (making this easy to replicate). Will likely start out with somewhat-expensive hardware and work over time on reducing
- achieve full self-balancing, self-driving at **20 miles per hour**
- show a live Birds Eye View (BEV) around the bike similar to what's shown by self-driving cars to passengers
- tracking and predicting cars/pedestrians
- detecting wet or rough terrain and adjusting for it
- eliminating other bike specific challenges that cars don't have to deal with

Eventually, this repository will provide instructions to turn your regular e-bike into
one that has self-balancing and self-driving capabilities.

