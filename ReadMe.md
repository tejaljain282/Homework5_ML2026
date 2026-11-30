# Tutorial: Using ChatGPT for Biomedical R and Gene-Expression Work

## Purpose

This tutorial introduces a practical way to use ChatGPT (OpenAI) as a learning and coding assistant for biomedical data science. The worked example uses a small, reproducible PCA workflow modeled on the TB NanoString course project (179 participants, 107 TB-related genes, and a `TB_Status` label for active TB versus latent TB infection).

## 1. Get access

1. Open [https://chatgpt.com](https://chatgpt.com).
2. Sign in or create an account.
3. Select an available ChatGPT model in the model picker. Model names and access limits can change.
4. This tutorial uses the ChatGPT web interface; no API key, R package, or local model installation is required.

Official resources:
- [ChatGPT](https://chatgpt.com/)
- [OpenAI Help Center](https://help.openai.com/)
- [OpenAI API documentation](https://developers.openai.com/api/docs/)

## 2. Worked example: ask ChatGPT to explain a PCA workflow

Copy this prompt into ChatGPT:

> I have a TB NanoString dataset with 179 participants and 107 gene-expression variables. The first column contains the TB status (active TB or LTBI), and the remaining columns contain gene-expression values. Explain how I can separate the TB status from the gene-expression data and perform PCA in R.
> Please provide R code to plot PC1 versus PC2, with the points colored according to TB status.
> Also explain the assumptions and limitations of PCA. Make sure the code does not include TB status as a predictor in the PCA and that all gene-expression variables are numeric. Explain whether scaling the data is necessary since different genes may have different ranges of expression. Please do not make up any results.
> 
## 3. Reproduce the example in RStudio

Place the course-provided `TBnanostring.rds` file in your R project's working directory. The file is not included in this tutorial; use only the authorized course copy.

```r
# Read data
tb_data <- readRDS("TBnanostring.rds")

# Inspect structure and labels
str(tb_data)
dim(tb_data)
table(tb_data$TB_Status, useNA = "ifany")

# Separate status from gene expression
tb_status <- factor(tb_data$TB_Status)
expression_data <- tb_data[, setdiff(names(tb_data), "TB_Status")]

# Confirm numeric expression columns
stopifnot(all(vapply(expression_data, is.numeric, logical(1))))

# Handle missing values transparently for this simple example
keep <- complete.cases(expression_data) & !is.na(tb_status)
expression_data <- expression_data[keep, , drop = FALSE]
tb_status <- droplevels(tb_status[keep])

# PCA
pca_fit <- prcomp(expression_data, center = TRUE, scale. = TRUE)

# Plot PC1 and PC2
pca_plot_data <- data.frame(
  PC1 = pca_fit$x[, 1],
  PC2 = pca_fit$x[, 2],
  TB_Status = tb_status
)

library(ggplot2)
ggplot(pca_plot_data, aes(PC1, PC2, color = TB_Status)) +
  geom_point(alpha = 0.8, size = 2) +
  theme_minimal() +
  labs(title = "PCA of TB NanoString expression data")
```

The example uses complete-case filtering for simplicity. For a real analysis, inspect the amount and pattern of missingness and justify the missing-data strategy. Check whether the course instructions require a different preprocessing method.

## 4. Worked example: use ChatGPT to debug an R error

Copy this prompt:

> My R Markdown document stops with `object 'pca_plot_data' not found`. Explain likely causes. Show me how to check whether the code chunk that creates `pca_plot_data` ran, whether the object name is consistent, and whether the plotting chunk occurs after the data-preparation chunk. Do not assume the plotting library is the problem.

Then check the answer yourself in RStudio:

```r
exists("pca_plot_data")
ls()
```

If the object does not exist, run the data-preparation chunk before the plotting chunk. In an R Markdown document, knit from a fresh session to make sure the report does not depend on objects left over in the interactive workspace.

## 5. Ask for an explanation, not just code

A stronger follow-up prompt is:

> Explain each line of the PCA code. Tell me why `TB_Status` is excluded from the expression matrix, why `center = TRUE` and `scale. = TRUE` are used, and what PC1 and PC2 represent. Identify any assumptions I should check before interpreting the plot.

This helps you learn the method and decide whether the proposed analysis is appropriate.

## 6. Tips and pitfalls

- **Give context:** State the data dimensions, column names, software, package versions, and the exact error message.
- **Ask for assumptions:** Ask the model to explain preprocessing, missing data, scaling, and statistical assumptions.
- **Do not invent results:** Ask the model to provide code, not fabricated p-values, plots, or conclusions.
- **Run code locally:** ChatGPT output is a suggestion. Execute it in RStudio and inspect warnings and errors.
- **Check object names and chunk order:** Many R Markdown errors occur because an object was never created or a chunk ran out of order.
- **Check package documentation:** Function arguments and behavior can vary by package version.
- **Verify references:** Search for every paper and confirm that it supports the statement.
- **Protect data:** Do not upload PHI, controlled-access data, or confidential information to a public AI service.
- **Preserve reproducibility:** Record the model name/version shown, date, prompt, R version, package versions, and any edits.

## 7. Official references

- [ChatGPT](https://chatgpt.com/)
- [OpenAI Help Center](https://help.openai.com/)
- [OpenAI API documentation](https://developers.openai.com/api/docs/)
- [OpenAI data controls in ChatGPT](https://help.openai.com/en/articles/7730893-data-controls-in-chatgpt)
- [OpenAI data controls for the API](https://developers.openai.com/api/docs/guides/your-data)
- [Vaswani et al. (2017), Attention Is All You Need](https://arxiv.org/abs/1706.03762)
- [OpenAI GPT-4 Technical Report](https://arxiv.org/abs/2303.08774)
