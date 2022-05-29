Welcome to the phd_thesis_app wiki!

This application has been prepared within the scope of the doctoral thesis titled "A Decision Analysis Approach for Selecting Software Defect Prediction Method in the Early Phases". It enables the early phase defect prediction methods to be evaluated in accordance with the determined criteria and ranked by utilizing the fuzzy TOPSIS technique. The implementation of the fuzzy TOPSIS algorithm is adopted from Chen [1] by using the formula summarized by Nădăban et al. [2].  

The general steps for applying the Fuzzy TOPSIS technique can be summarized as follows:

Step 1. The linguistic variables and their corresponding fuzzy values were determined.
Step 2. The decision makers evaluate the ratings for each alternative with respect to each criterion by using the determined linguistic variables.
Step 3. The ratings of the DMs is converted into the fuzzy decision matrix by using triangular fuzzy numbers.
STEP 4. The fuzzy decision matrix of each DM is merged and calculated as a combined fuzzy decision matrix.
Step 5. The combined decision matrix is converted into normalized by using cost / benefit criteria.
Step 6. Compute the weighted normalized fuzzy decision matrix. 
Step 7. Compute the Fuzzy Positive Ideal Solution (FPIS) and Fuzzy Negative Ideal Solution (FNIS)
Step 8. Compute the distance from each alternative to the FPIS and to the FNIS by using Euclidian distance.
Step 9. Compute the closeness coefficient (CC) for each alternative.
Step 10. Rank the alternatives based on their CC.


[1] C.T. Chen, Extensions of the TOPSIS for group decision-making under fuzzy environment, Fuzzy Sets Syst. 114 (2000) 1–9. https://doi.org/10.1016/S0165-0114(97)00377-1.
[2] S. Nădăban, S. Dzitac, I. Dzitac, Fuzzy TOPSIS: A General View, Procedia Comput. Sci. 91 (2016) 823–831. https://doi.org/10.1016/j.procs.2016.07.088.