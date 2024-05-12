## Proposition

### Original ideas

1. Define what makes a video viral will be a custom logic. For example, a video by a famous YouTuber might reach 20million views while having 1million subscribers. At the same time, a video from a 10k subscribers YouTuber might reach 2million, which would be a higher (and more interesting) impact. This will require the implementation of some rule to set thresholds about what is a "success-story"

2. To arrive to 1. we first need to gather data. Initially we will collect daily videos that are trending in UK, along with the trending position for that date. This will allow us to sample interesting videos from YouTube. Then based on 1., we will split the data into "success" vs "non-success" stories (labelling).

3. The project will be approached on three different levels:<br>
a) Supervised Learning (predicting "success"/"non-success" based on input video<br>
b) Data Analysis and Viz on what are the common characteristics of a success
c) Time Series data to predict potential growth of views
