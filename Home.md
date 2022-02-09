# TL-RNN

## Model Training

The model is trained on a triplet loss. This means, that always three samples from two different users are drawn. The anchor and the positive sample belong to the same individual, whereas the negative sample is from another user. This way, the individual behaviors can be contrasted, which leads to a model that is able to learn what it means to be sequentially similar. The triplet comparison is symbolized in the next figure (Vamosi, Reutterer, Platzer):


[[/images/Model_Structure.png|alt=octocat]]

![](github.com/vamosi/tl_rnn/images/Model_Structure.png)





Vamosi, Reutterer, Platzer: A deep recurrent neural network approach to learn sequence similarities for user-identification, Decision Support Systems, https://doi.org/10.1016/j.dss.2021.113718


