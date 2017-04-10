# To words:
## 1.Binarization  
![demark_denosie](https://cloud.githubusercontent.com/assets/11898075/20555228/d8791cca-b19b-11e6-8066-d71e969f35e9.jpg)    
## 2.Detect Line Height  
![Lineheight](https://cloud.githubusercontent.com/assets/11898075/20555319/5fbb609e-b19c-11e6-889f-caddd0621b33.png)  
## 3.Wrap words to box with rectangle  
![demark_cropped_denoise](https://cloud.githubusercontent.com/assets/11898075/20555243/ee8e84be-b19b-11e6-96c3-472c801c5e81.jpg)
## 4.crop red-mark like words  
![mark_cropped](https://cloud.githubusercontent.com/assets/11898075/20555296/38a7ce16-b19c-11e6-97a2-0363e6ba70d7.jpg)
## 5.for each red_mark,find the word-box closest to it  
![targets](https://cloud.githubusercontent.com/assets/11898075/20555283/2568067c-b19c-11e6-8305-2635969c800d.jpg)

## 6.put these word-box to an array  
```
targets=[] # get targets field
for point in points_mark:
	for i in xrange(0,len(crops_demark)):
		for crop in crops_demark[i]:
			if crop[0] < point[0] < crop[2] and crop[1] < point[1] < crop[3]:
				targets += [crop]
```
## 7.lookup this array and identify each word-box in it  
## 8.save the identify result to array_b  
## 9.translate each word in this array and print to console  


# mark require
1. never touch the word
2. never connect two line

# photo require
1. the high resolution, the better, but it will extend the run time
2. suggest natural light is recommend, cause quality is high and color is evenly distributed



