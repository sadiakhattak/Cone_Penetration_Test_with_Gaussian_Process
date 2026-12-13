Title: Gaussian Process Model for the Cone Penetration Test (CPT): 
Summary: It is a project for predicting the cone resistance (qc) and uncertainty of that prediction. By cone resistence it means what resistance in qc will the cone meet against the soil between known CPTs.
It is also compared with KNN model.

Motivation: This project helps in prediction and finding the data for places where actual physical digging or testing is quite expensive.

Data: Data was obtained from Dutch BRO public API with 49019 measurements for 40 CPTs.

Some Facts: log10 was used since data for qc was right skewed. 
8 CPTs were hidden as they were later used for testing data.
Training readings were averaged into 0.5 m slices so the GP runs quickly.

How to Run the File: The Gaussian_Process_for_cPT is the main file and all code is in it run the cells.

Results:
Gaussian Process Model
RMSE : 0.39987212997915184
RMSE baseline: 0.7460821976375731
Calibration: 0.8918348502836038
KNN Model
RMSE KNN : 0.3963687817195463
The GP and KNN RMSE values are almost same (GP RMSE=0.399 and KNN RMSE=0.396). The GP besides the RMSE also gives an uncertainty(the Calibration value) meaning 89% of unknown/hidden values fell inside its 95% range.
Also the length scales were: x: 148m, y: 125m and elevation: 1.54m

Limitations: Dataset is very small, i.e. only 31 cpts for the training and 8 for testing. One cpt was removed from the training data since all its location and depth was same for a CPT data that was in the test set. Also the GP model is slightly overconfident.

Findings: Initially when there were 32 cpts, the calibration was 90% reduced to 89% and RMSE was 0.38 and rose to 0.40 when it was removed. I also found that results for the areas closer to the cpt spots had higher certainty level as compared to the areas that are further from it. 

![Cross-section](Figure/cross_sectionrefined.png)
