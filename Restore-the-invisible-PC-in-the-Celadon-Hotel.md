This tutorial is a companion of sorts to [the 'Invisible PCs and Bench Dudes exist at the Celadon Hotel and most of the Safari Zone rest houses' bugfix](https://github.com/pret/pokered/wiki/Bugs-and-Glitches#invisible-pcs-and-bench-dudes-exist-at-the-celadon-hotel-and-most-of-the-safari-zone-rest-houses) and involves an alternative method of fixing that bug, even though the original intent was likely to remove them.

First, start by opening [maps/CeladonHotel.blk](https://github.com/pret/pokered/blob/master/maps/CeladonHotel.blk) in Polished Map. You'll see the following:

![image](https://user-images.githubusercontent.com/17090935/182952178-a1a54482-314f-40db-a58b-0d26ff82f753.png)

The upper-right corner of the map, just before the table, is where we want to implement our PC. Since the code for this PC already exists in the hidden objects code in [data/events/hidden_objects.asm](https://github.com/pret/pokered/blob/master/data/events/hidden_objects.asm), we don't need to do anything with the code, rather just add the PC tiles from the tileset to that corner, like so:

![image](https://user-images.githubusercontent.com/17090935/182953068-4619bb82-2766-486c-967f-c022954da0f5.png)

This will now restore the Celadon Hotel PC for use. Then just remove the ones at the Safari Zone rest houses as per the bugfix and you're done!
Pretty simple!