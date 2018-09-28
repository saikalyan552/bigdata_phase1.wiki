# Twitter Application

## Phase-1

### Team members:

**Vytla Sai Kalyan**

student Id:**16273044**

**Karumanchi Pranitha Saroj**

student Id:**16273357**

**Sushma Sri Surapaneni**

student Id:**16273359**

## **APPROACH**

### **Step 1:** 

First we need to retrieve tweets from twitter for that we used python code in which keyword 'India' is used to obtain tweets related to that.

[retrieve data](https://github.com/saikalyan552/bigdata_phase1/blob/master/phase-1/extract%20twitters.zip)

### **Step 2:**

Now, We need to extract hashtags and urls using command line json processor which is **jq.entits.hashtags[].text sample.JSON > hashtags.txt** and **jq.entits.urls[].text sample.JSON > urlscollection.txt**

output:[extracted hashtags](https://github.com/saikalyan552/bigdata_phase1/blob/master/phase-1/extract%20hashtags.zip)

### **Step 3:**

Then, we execute that retrieved hashtags and urls in hadoop using wordcount program.

output:[hadoop output](https://github.com/saikalyan552/bigdata_phase1/tree/master/phase-1/hadoop%20output)

### **Step 4:**

Also, we need to execute in spark, so install scala and run the wordcount program.

Input & output files:[output spark](https://github.com/saikalyan552/bigdata_phase1/tree/master/phase-1/spark%20output)

[Github link](https://github.com/saikalyan552/bigdata_phase1)









