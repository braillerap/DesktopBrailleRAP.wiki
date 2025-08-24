Since the start of the project we always try to increase the printing speed. The problem contraint is a follow :

- There is a single stylus. So we need to move the stylus over each dot to emboss. We are dreaming of a multi stylus BrailleRAP, but at this time we have only one.
- The embossed material is move by a friction system. It is reliable on quality 160g paper, but on plastic or metal sheet, continuously moving straight and forward cause some lack of precision, just because these material stick less on silicone joint.

So the problem is to limit straight and forward moving and find the shortest path passing by all dots to emboss. Limit straight and forward move is easy, you only have to sort all dots positions by the distance from the top of the material sheet. Finding the shortest path, is a bit more complex, this problem is well known as "the salesman problem" and is still a research subject. The main issue is to solve the problem without exploding the ressources consomption.

Historically we find an acceptable solution for Braille only. This solution gave the ability to emboss a full A4 page in less than 3mn, but the algorithm make strong hypothesis about dots relative position from each other.

The release of DesktopBrailleRAP and is ability to mix Braille characters and vector graphics change the game.

# The Forward Only geniune algorithme

Since our first test in Braille we sort all dots on page in Y axis the in X axis. For each used Y coords, we sort the X position in ascending order, on the next line we sort the X positions in descending order.

![Sorting algorithm description](https://github.com/braillerap/DesktopBrailleRAP/wiki/img/braille_print.png)

This algorithm function well as all lines of dots in Braille characteres are aligned, and it garantee that the material is moving only in the forward direction. This algorithm is still available in DesktopBrailleRAP as **Forward only** option and give very good embossing result on any material. 

# First Bloc optimization

As soon as you insert some vector graphics on the page, you break the rule of having all dots well aligned in line. As the algorithm try to move the material with forward only rules, the BrailleRAP spend is time moving from the right to the  and back, just because some dots are spaced by a few tenth of millimeters.

For the first release of DesktopBrailleRAP we implement a new version of the forward only algorithm. Instead of strictly sort the dots on Y ascending order, the algorithm allow some tolerance on the Y position, considering for example that a dot at Y=10,5 is on the same line as Y=10,6. Giving a tolerance of a few tenth of millimeters, we achieved a fastest embossing speed that work well on paper and some material, just because backward movement are limited to a few millimeters. But on recycled can aluminium its enough to have some misaligned point in Braille, which make the document useless for Braille Reader. 

This version of the algorithm is available in DesktopBrailleRAP option under the name **Easy Optimization**.

# Back to optimization

Since we released DesktopBrailleRAP i often think we can do something faster by building a better path thru each dot on page. I've already written the problem is named **the salesman problem** and is not easy to solve. Fortunately as it is a famous optimization problem there is a lot of litterature about it around the web. And it appear that the **greedy** algorithm is not **the** solution because some times it optimize only a local configuration, it appear to be an elegant solution, not the best but a good one. The **greedy** consist only to reach the nearest point you must path thru. To avoid to have to long back and forward move, i just separate the page in bloc, as i do for the easy optimization, but considering a bloc of 12mm (the Braille cell height) would be a good alternative.
After implementing the greedy algorithm as a third optimization option, i made some test on 2 files for A3 dimension page.

the first file is a single line of text (Braille) and a svg of an element to mix vector graphics and Braille.


![Test1](https://github.com/braillerap/DesktopBrailleRAP/wiki/img/algo_test1.png)

the second one is only three line of text, but with a custom spacing between each line.

![Test2](https://github.com/braillerap/DesktopBrailleRAP/wiki/img/algo_test2.png)

with each of the test file i test embossing different speed / acceleration / algo to check the embossing quality (dots alignments) and the effect on speed.

the result are as follow, the new optimization is called **strong
optimization** in DesktopBrailleRAP. The tests were mades on quality paper that stick on paper roll. 8000 mm/mn is the fastest speed achievable with a well build BrailleRAP and a 8 bits MKS board. 


## Test1

| Speed (mm/m) | Accel (mm/s-2) | **forward only** | **easy** | **strong**| Quality |
|--------------|----------------|------------------|----------|----------|---------|
|4000|1500|00:08:20|00:04:09|00:02:26|good|
|4000|3000|00:08:14|00:04:00|00:02:18|good|
|4000|6000|00:08:11|00:03:56|00:02:15|good|
|8000|8000|00:04:46|00:02:40|00:01:52|good|


## Test2

| Speed (mm/m) | Accel (mm/s-2) | **forward only** | **easy** | **strong**| Quality |
|--------------|----------------|------------------|----------|----------|---------|
|4000|1500|00:01:56|00:01:27|00:01:18|good|
|4000|6000|00:01:44|00:01:21|00:01:14|good|

## Conclusion


As we can see in result increasing the speed and acceleration as some succes, but the new **strong optimization** do better at the lowest speed which decrease the risk of slip between the paper roll and the material sheet. As this option is not a good option for metal sheets, it can be used on paper for every day use and nearly double the speed of embossing a page.

We can also see that the new optimization is efficient when graphics and Braille are mixed, with Braille only the small gain is not worth taking the risk of misalignment.