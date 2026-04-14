#  ML flow experiments
import dagshub
dagshub.init(repo_owner='Shahbaz78669', repo_name='MlflowExperiments', mlflow=True)

import mlflow
with mlflow.start_run():
  mlflow.log_param('parameter name', 'value')
  mlflow.log_metric('metric name', 1)