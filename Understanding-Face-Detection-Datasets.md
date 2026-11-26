# WIDER FACE Dataset

This is a challenging dataset which is used for benchmarks.
Dataset layout
1. Train images - 12800
2. Val images - 2903 
3. Test images - 323

Annotations for each image in these splits are categorized by levels - easy, medium and hard. 
Simply put, an image in val can have an annotation with 5 bounding boxes. But, 3 of those boxes can be easy level, 1 can be medium and 1 can be hard. 

1. Train - Total faces = 159424. No level (easy,medium,hard) split since its training data. 
2. Val - Total faces = 35895. Easy = 6496 (18%), Medium = 5482 (15%), Hard = 16803 (47%) and Invalid / Really small = 7114 (20%)
3. Test - Total faces = 3813. Easy = 715 (19%), Medium = 626 (16%), Hard = 1836 (48%) and Invalid / Really small = 636 (17%)

Average Precision can be a single score calculated using all faces irrespective of their easy, medium and hard levels
Level wise AP can be calculated too. In that case, when model gives predictions, we only evaluate them against those GT annotations which are belonging to easy, medium and hard levels to get an AP for Easy, Medium and Hard. 
We ignore evaluation using the Invalid / really small annotations. This is because our model won't pick them up in most cases and scoring on them can reduce our AP values. 

