Welcome to the pMHC-TCR-binding-prediction wiki!

# Data preprocessing and encoding
The sequences of protein used in the project compromised of CDR1, CDR2, CDR3 regions from alpha and beta chains of TCR molecule. And for the remain parts including HLA classes and the sequence of neoantigen, considering to the current dataset is too small to train a complex neural network, we will apply one-hot encoding for them. The Atchley factors will be implemented to encode the sequence of protein from TCR.

