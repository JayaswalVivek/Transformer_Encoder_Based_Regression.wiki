**Notation**
1. N_Dim: Number of input dimensions i.e., the length of the GLoVE embedding vector
2. N_Heads: Number of self-attention heads in a transformer encoder (TE) layer
3. N_Layers: Number of TE layers
4. TE_Dropout_Rate: Dropout rate for a TE layer
5. N_Dim_Feedfwd: Number of dimensions for the feed-forward network (FFN) in a TE layer
6. Decoder_FFN: Width of the FFN that acts as the decoder with comma-separate values for the number of nodes in a hidden/output layer 
7. Pos_Enc_Dropout_Rate: Dropout rate for positional embedding
8. RMSE: Root Mean Square Error
9. N_Model_Param: Total number of model parameters

**Table 1: RMSE values for various model architectures (each model architecture corresponds to a different number of input dimensions, encoder layers, and width/depth of FFN) . The input data set of 2146 observations was split into training and test sets in the ratio 7:3 and the RMSE values were obtained using the test set**

|S. No.|	N_Dim|	N_Heads|	N_Layers|	TE_Dropout_Rate|	N_Dim_Feedfwd|	Decoder_FFN|	Pos_Enc_Dropout_Rate|	RMSE|	N_Model_Param|	
| --- |	--- | --- | --- |	--- | --- | --- |	--- | --- | --- |
1| 50| 1| 1| 0.1| 2048| 30, 10, 1| 0.1| 0.677| 436447
2| 50| 1| 1| 0.1| 1024| 30, 10, 1| 0.1| 0.672| 229599
3| 50| 1| 1| 0.1| 512| 30, 10, 1| 0.1| 0.669| 126175
4| 50| 1| 1| 0.1| 256| 30, 10, 1| 0.1| 0.681| 74463
| | | | | | | | | 
5| 100| 1| 1| 0.1| 2048| 30, 10, 1| 0.1| 0.679| 908447
6| 100| 1| 1| 0.1| 1024| 30, 10, 1| 0.1| 0.669| 496799
7| 100| 1| 1| 0.1| 512| 30, 10, 1| 0.1| 0.665| 290975
8| 100| 1| 1| 0.1| 256| 30, 10, 1| 0.1| 0.664| 188063
| | | | | | | | | 
9| 200| 1| 1| 0.1| 2048| 30, 10, 1| 0.1| 0.684| 1972447
10| 200| 1| 1| 0.1| 1024| 30, 10, 1| 0.1| 0.698| 1151199
11| 200| 1| 1| 0.1| 512| 30, 10, 1| 0.1| 0.693| 740575
12| 200| 1| 1| 0.1| 256| 30, 10, 1| 0.1| 0.690| 535263
