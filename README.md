# Dual-of-FFNN-via-Lagrangian-NN

Dual form of Feedforward NN for classification
June 2026
DOI: 10.13140/RG.2.2.27453.63204
LicenseCC BY 4.0
Akshay PatilAkshay Patil

Various Models Implemented ->

DeepSVMNetwork -> Lagrangian Multipliers in the weights (in summation) of the layers same as the Lagrangian Multipliers in the Activation Function

Hyperparameter Setting 1 -> 
[1000, 800, 600, 400, 200, 100]
Epoch: 60 / 500 Train Loss :0.00130106 Train Accuracy : 0.5568 Val Accuracy : 0.4469 -> Later overfits

Hyperparameter Setting 2 -> Performs analogous to FFNN of same hyperparameter setting demonstrating the universability of the model
[1500, 750, 320, 160, 80]  
Epoch: 45 / 500 Train Loss :0.00095639 Train Accuracy : 0.6836 Val Accuracy : 0.4927

DeepSVMNetworkwithResidualSkipCOnnections -> # Case 1 with Residual Skip Connections 

Hyperparameter Setting 1 -> # [1000, 800, 600, 400, 200, 100]
Epoch: 16 / 500 Train Loss :0.00079686 Train Accuracy : 0.7261 Val Accuracy : 0.4913

DeepSVMNetworkwithDifferentLagrangianActivationFunctionsthanWeights -> 
Case 1 with different Lagrangian Multipliers in the weights and in the corresponding Activation function
Epoch: 7 / 500 Train Loss :0.00078004 Train Accuracy : 0.7314 Val Accuracy : 0.4880

DeepChebyshevSVMNetworkwithFeatureMap
Case 1 with nonlinear Feature Map in the Weights as well as the input and hidden layer nodes , but preserving the dimensions in the map
Epoch: 9 / 500 Train Loss :0.00063164 Train Accuracy : 0.7808 Val Accuracy : 0.4979

DeepChunkedChebyshevSVMwithKernelFunction
Case 1 with first taking dot product between the x_j in the sum in the weights and x_i , and then applying a kernel function of 
Chebyshev Polynomial 
Epoch: 2 / 500 Train Loss :0.00136436 Train Accuracy : 0.5301 Val Accuracy : 0.4561 -> Later overfits .. lower the number of chebyshev degrees if need be


