
# Lord of the Rings MLOPS

LLM lifecycle project.

Meeting room booking agent adapted for ML/LLM lifecycle course.

- main is treated as the approved baseline and passes the quality gate.
- candidate represents a new model or prompt version under evaluation.

The quality gate reads evaluation metrics from MLflow and checks whether the candidate meets the required quality threshold.
If the candidate accuracy is greater than or equal to 0.95, the workflow succeeds.
If the candidate accuracy is below 0.95, the workflow intentionally fails with exit code 1 to prevent promotion of a lower-quality version.
Therefore, a failed evaluation workflow on the candidate branch is expected when the candidate does not satisfy the required quality threshold. 
