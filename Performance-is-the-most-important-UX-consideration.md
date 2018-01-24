When you hear people around you discuss about UX, they often mean it's video embedding, parallax effect on homepage, beautiful full-sized photos or copy they think catchy to grab attentions. But those things are not appreciated as expected besides it rather destroy user experiences by forcing users to wait three seconds.

When you hear people say
> We're customer-centric. 

but if you find they are not doing maximum investment to improve site performance, they're probably having
> money-first, customer-second (maybe third)

strategy model which eventually leads to losing number of users by destroying trust between themselves and users.

#### Leaving site performance as poor as rank F for more than six months proves enough they don't care users at all.

You should stop sweating on it if you don't get any help form marketing as it's not going to work on your own efforts. We definitely need work together.

***
# In My Case
I've been running a couple of websites and I admit they were not fast enough for me to complain other business models for being slow.

One of them is my portfolio site and its rank for PageSpeed was as bad as C (74%) and YSlow was also C (79%) on [GTmetrix](https://gtmetrix.com/). I've tried a couple of tricks I knew to improve both of them but it seemed I've hit the ceiling at some point. It was some times ago.

But there's one more thing that I could apply. Leveraging caching; this was what GTmetrix suggested to me.

So I tried it. It was a bit intimidating to me as I'm still new to Nginx. But what would I lose if I fail? [Leveraging Caching](https://github.com/kdaisho/Blog/wiki/Leveraging-caching)

# Results
I'm quite happy with the results and the fact that I didn't destroy my sites.
I tweaked caching of 3 sites below.
* [daishodesign.com](http://daishodesign.com/)
* [mybrailler.com](https://mybrailler.com/home)
* [quebec3.com](https://quebec3.com/)

Let's take a look one by one.
## [daishodesign.com](http://daishodesign.com/)
Portfolio site built on static HTML with a help from AngularJs(1.5)
#### Before
*PageSpeed: C (74%), YSlow: C (79%)*
![PageSpeed of portfolio](https://user-images.githubusercontent.com/10104683/34920674-3b8fc2c8-f944-11e7-9307-6362adb3c681.jpg)

#### After
*PageSpeed: C (93%), YSlow: C (89%)*
![PageSpeed of portfolio](https://user-images.githubusercontent.com/10104683/34921857-867a58dc-f955-11e7-9ff3-a1f7fd32ad7c.jpg)

Oh boy it's a hit!; Improving PageSpeed by 19% and YSlow by 10%

## [Quebec3.com](https://quebec3.com/)
Blog built on Laravel5.5
#### Before
*PageSpeed: B (87%), YSlow: C (72%)*
![PageSpeed of Quebec3](https://user-images.githubusercontent.com/10104683/34921891-33ba0e3e-f956-11e7-8e7b-ad2e400877b4.jpg)

#### After
*PageSpeed: A (92%), YSlow: C (73%)*
![PageSpeed of Quebec3](https://user-images.githubusercontent.com/10104683/34921902-3ddeeaec-f956-11e7-96ec-7496f2f134dc.jpg)

Improvement for this site is not so impressive as it was originally not so bad; PageSpeed by 5% and YSlow by 1%. But it's ranked `A` for PageSpeed which is very satisfying :)

## [MyBrailler.com](https://mybrailler.com/home)
Braille typing practice app built on Angular4
#### Before
*PageSpeed: A (95%), YSlow: B (86%)*
![PageSpeed of MyBrailler](https://user-images.githubusercontent.com/10104683/34921975-6599d1f4-f957-11e7-9697-523c1c6e6348.jpg)

#### After
*PageSpeed: A (98%), YSlow: A (93%)*
![PageSpeed of MyBrailler](https://user-images.githubusercontent.com/10104683/34921979-76963268-f957-11e7-996c-ff093b093d16.jpg)

This site is a unique one compared to others as it is a typing practice website for visually impaired users. It has less images but it runs tons of JavaScript as it is SPA.
Improvement: PageSpeed by 3%, YSlow by 7%

It lands on `A` for both criteria. Nearly perfect :)

# To sum up
Keep seeking for room to improve your site performance is the quality of must-have as a developer today. There are tons of considerations for your sites to increase chances to appear on the first page in search engines and you still might hear SEO is the key for it.

Improving the page performance could be one of shortcuts to improve SEO because modern search engines are designed to benefit all users by providing what users want in a most effective manner. Page speed plays an important role for it. 

Some might think, including myself a homepage filled 3 MB gorgeous parallax effect with 2 seconds of loading time is shit, but no one on earth complaints about lightweight website for being fast.

Everyone can get benefit. Literally EVERYONE.