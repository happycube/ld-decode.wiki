# Domesday Duplicator 

<img src="https://user-images.githubusercontent.com/56382624/183899501-a1914f3f-0710-4095-8f0e-b84e6d266d1c.png)"  width="500" height="">

The Domesday Duplicator is a USB 3.0 hardware solution for capturing LaserDisc RF at 40msps 10-bit suitable for use capturing many FM RF based formats as well.

It has capture software for Windows/Linux/MacOS.

Its documentation orignally lived on [Domesday86.com project pages](https://www.domesday86.com/?page_id=978) but is now moved onto GitHub.


# Docs 


- [Harry's Current Cross-platform Usage Docs](https://github.com/harrypm/DomesdayDuplicator#domesday-duplicator-ddd-with-docs-version)

- [How to Order a Domesday Duplicator (DdD) for Dummies](https://docs.google.com/document/d/1k2bPPwHPoG7xXpS1NCYEe3w_jD_ts0yRCp-2aQ6QoKY)

- [Simons DomesDay Duplicator Wiki - Hardware & Software Development](https://github.com/simoninns/DomesdayDuplicator/wiki)


## Physical Gain Control 


![Sony ILCE-7RM3 DdD Gain DIP](https://user-images.githubusercontent.com/56382624/213614733-c80425f3-571f-472f-a17b-b714803fe90c.JPG)

0000 is 1-2-3-4 dips, In orientation to bottom numbers up is 1 and down is 0.

All selected in this up position is 1111 or 2.02 Minimum Gain When dip’s 2-3-4 are down it's 1000 this is the maximum gain of 8.5, the table below shows all possible positions.

|**Configuration**|**Switch Position**|**Gain**|
|-----------------|-------------------|--------|
| 15              | 1111              | 2.02   |
| 7               | 0111              | 2.17   |
| 11              | 1011              | 2.27   |
| 13              | 1101              | 2.45   |
| 3               | 0011              | 2.54   |
| 14              | 1110              | 2.59   |
| 5               | 0101              | 2.79   |
| 6               | 0110              | 3.02   |
| 9               | 1001              | 3.04   |
| 10              | 1010              | 3.34   |
| 1               | 0001              | 3.8    |
| 12              | 1100              | 4      |
| 2               | 0010              | 4.4    |
| 4               | 0100              | 6      |
| 8               | 1000              | 8.5    |