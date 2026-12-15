# Engineering Mathematics · Korea University

**Undergraduate coursework · 2019 · MATLAB**

**Team lead** · Seokhee Han  ·  **Teammates** · Hyelee Chung and Jongho Hwang

I took this course as an undergraduate while pursuing Computer Science and Engineering as a second major. The three of us completed seven projects together. The first experiment below is the one I still think about when I choose a numerical step size.

## Three experiments to explore

### [02 · When does a smaller step make a derivative worse?](Project2_Derivation_Integration_TaylorApproximation/Project_2.ipynb)

We compared forward differences with the exact derivatives of **x²**, **cos(x)** and **sin(x)/x**. I expected smaller steps to keep improving the approximation. All three curves turned upward.

![All three error curves reach a minimum at step 8 and rise again as the step size shrinks.](derivative-error.png)

*Original MATLAB output from `testDerivative.m`. At horizontal position k, the step size is 10⁻ᵏ. The vertical axis shows the sum of squared errors on a logarithmic scale.*

In this test, the smallest errors occurred near **h = 10⁻⁸**. As the step shrinks, subtracting nearly equal function values loses significant digits. Dividing by a tiny step magnifies the effect of rounding. That plot changed how I check a numerical result. I now look at how it behaves over a range of step sizes.

### [03 · Which row should become the pivot?](Project3_GaussianElimin._SolutionSystem_EigenVectorCustomApp/Project_3.ipynb)

We implemented Gaussian elimination with partial pivoting and back substitution. Look for the row swap in Part 1. Choosing the largest remaining entry in magnitude keeps the elimination multipliers at or below one in magnitude. We also timed our solver against MATLAB’s `A\b` on matrices of four sizes. Today I would add a residual check alongside those timings.

### [05 · How does one example change the weights?](Project5_NonLibrary_FeedForward_BackProp_NeuralNet/Project5_NonLibrary_FeedForward_BackPropagation_FullyConnectedLayerNetwork.ipynb)

We implemented forward propagation and backpropagation in MATLAB. The most revealing test starts with a single input, `[0.4, 0.37]`, and fixed weights. It prints the error signals and updated weights for both layers. The final plot compares the original labels with the network’s predictions on the same data. It shows what the network learned on those points, leaving generalization an open question.

## All seven projects

| Notebook | What we did |
| --- | --- |
| [01 · Symbolic math and plotting](Project1_MatlabPlotting_SymbolicTools/Project_1.ipynb) | Evaluated limits, plotted functions, and cleaned data for visualization. |
| [02 · Numerical calculus](Project2_Derivation_Integration_TaylorApproximation/Project_2.ipynb) | Measured differentiation error and compared numerical integration with a Taylor series approximation. |
| [03 · Linear systems](Project3_GaussianElimin._SolutionSystem_EigenVectorCustomApp/Project_3.ipynb) | Built a solver, modeled interdependent demand, and explored eigenvectors interactively. |
| [04 · Regression and PCA](Project4_%20FunctionFitting_PCA_Linear_Regression/Project_4.ipynb) | Fitted Kickstarter funding trends and examined how principal component selection affected housing regression. |
| [05 · Neural networks](Project5_NonLibrary_FeedForward_BackProp_NeuralNet/Project5_NonLibrary_FeedForward_BackPropagation_FullyConnectedLayerNetwork.ipynb) | Implemented gradient descent and traced a weight update before training a binary classifier. |
| [06 · Image classification](Project6_CNN_ImageClassification/Project6.ipynb) | Used MATLAB’s neural network tools to train a CNN on three CIFAR-10 classes. |
| [07 · Final project](Final_Term_Project/Final_Project.ipynb) | Explored income prediction on the UCI Adult dataset using regression and a neural network. [Read the five slides](Final_Term_Project/Final_Project_Overview.pdf). |

## Reading the archive

The notebooks retain the 2019 MATLAB code and saved outputs. GitHub’s preview is the easiest way to browse them. To rerun the work, use a MATLAB kernel and the relevant toolboxes. Some cells depend on course data or local files. For example, Project 3 writes `GuessElimination.m` but calls `GaussElimination`, and the final project expects `census1994.mat`, which is absent from this folder.
