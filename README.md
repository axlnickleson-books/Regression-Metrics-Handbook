# The Regression Metrics Handbook

**Axl Nickelson**  
*Machine Learning Evaluation Metrics Handbook Series — Volume II*

Official companion repository for *The Regression Metrics Handbook: Mathematical Foundations, Practical Implementation, Visualization, and Model Evaluation with Python and Scikit-Learn*.

## Companion materials

The companion archive contains 70 Python scripts, 52 PDF figures, a dependency list, and instructions for using the examples. Topics include absolute and squared errors, percentage and logarithmic errors, goodness-of-fit, asymmetric losses, deviance, weighted and multioutput evaluation, diagnostics, and practical regression case studies.

## Download and extract

1. Download `Volume02_Complete_Resources.zip` from this repository once it is available.
2. Open it using an archive utility that supports AES-256 ZIP encryption, such as 7-Zip or WinRAR.
3. Enter the access password printed in **Appendix C** of the book.
4. Extract the archive to a local folder.

The password is not published in this repository. Please do not post it in issues or redistribute the archive or its password.

## Running the examples

From the extracted resource folder, create an isolated Python environment and install the dependencies:

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
# Linux/macOS: source .venv/bin/activate
python -m pip install -r requirements.txt
```

The examples target scikit-learn 1.8.0. Some scripts are sequential code fragments and require variables created by preceding examples. Follow the relevant chapter or appendix in the book. Outputs may vary with software versions and platforms. The supplied original examples have not all been independently re-executed for this resource package.

## Repository contents

- `README.md`: this guide.
- `Volume02_Complete_Resources.zip`: encrypted companion archive (upload pending until the file appears in the repository).

## Usage and feedback

These supplementary materials are intended for readers to study and reproduce the examples in the book. Third-party dependencies and datasets remain subject to their own terms. No open-source license is granted by this repository. Please use GitHub Issues to report errors, including the relevant chapter, script, software versions, and a short description of the problem.

The full book is not distributed through this repository.
