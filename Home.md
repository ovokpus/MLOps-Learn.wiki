Welcome to the mlops-learn wiki!

<html>
<body>
<!--StartFragment--><main class="md-reader__body" style="transition: opacity 0.2s ease-out 0s, transform 0.2s ease-out 0s; color: rgb(255, 255, 255); font-family: &quot;Times New Roman&quot;; font-size: medium; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><article class="md-reader__markdown-content centered"><h1 id="machine-learning-development-operations-learning-project"><a class="md-reader__head-anchor" href="https://raw.githubusercontent.com/ovokpus/mlops-learn/main/README.md#machine-learning-development-operations-learning-project">#</a>Machine Learning Development Operations Learning Project</h1><h2 id="documents-participation-in-mlops-zoomcamp"><a class="md-reader__head-anchor" href="https://raw.githubusercontent.com/ovokpus/mlops-learn/main/README.md#documents-participation-in-mlops-zoomcamp">#</a>Documents Participation in MLOps Zoomcamp</h2><hr><p>When you are designing a machine learning system, your job doesn’t end with building the model—and achieving a high accuracy score and a low validation error! For the model to be actually helpful—you will have to consider deploying it, and also ensure that the model’s performance does not degrade over time. And MLOps is a set of<span> </span><em>best practices</em><span> </span>for putting machine learning models into production.</p><p><img src="https://user-images.githubusercontent.com/47279635/168582280-52820583-d0bb-4b46-add4-b2fa4c09bc1b.png" alt="image"></p><h2 id="%F0%9F%8E%AF-steps-in-a-machine-learning-project"><a class="md-reader__head-anchor" href="https://raw.githubusercontent.com/ovokpus/mlops-learn/main/README.md#%F0%9F%8E%AF-steps-in-a-machine-learning-project">#</a>🎯 Steps in a Machine Learning Project</h2><p>The various stages in a machine learning project can be broadly captured in the following three steps:</p><ol><li><strong>Design</strong>: In the<span> </span><code>design</code><span> </span>step, you are considering the problem at hand—to decide whether or not you’ll need a machine learning algorithm to achieve the objective.</li><li><strong>Train</strong>: Once you decide on using a machine learning algorithm, you<span> </span><code>train</code><span> </span>the model and optimize its performance on the validation dataset.</li><li><strong>Operate</strong>: The<span> </span><code>operate</code><span> </span>state captures the performance of the model after it’s deployed. Some of the questions that you’ll answer throughout the course, include:</li></ol><ul><li>If the performance of the model degrades, can you retrain the model in a cost-effective manner?</li><li>How do you ensure that the deployed model performs as expected—that is, how do you monitor the model’s performance in production?</li><li>What are the challenges associated with monitoring ML models?</li></ul><hr><h1 id="%F0%9F%97%92-what-is-mlops%3F"><a class="md-reader__head-anchor" href="https://raw.githubusercontent.com/ovokpus/mlops-learn/main/README.md#%F0%9F%97%92-what-is-mlops%3F">#</a>🗒 What is MLOps?</h1><p>When machine learning (ML) is used to solve a business problem, one could argue that delivering the model output to the end-user in a reliable way is an integral part of the machine learning process.</p><h2 id="%F0%9F%94%81-ml-model-life-cycle"><a class="md-reader__head-anchor" href="https://raw.githubusercontent.com/ovokpus/mlops-learn/main/README.md#%F0%9F%94%81-ml-model-life-cycle">#</a>🔁 ML Model Life-Cycle</h2><p>For a clearer picture, we can look at a life-cycle of a machine learning model:</p><pre class="hljs-pre md-reader__code-block" style="transform: translate3d(0px, 37px, 0px);"><code class="hljs">flowchart LR
    subgraph ML Model
        D([Monitor]) -.-&gt;|retrain when performance drops| B([1. Train])
        B --&gt; C([2. Deploy])
        C --&gt; D([3. Monitor])
        end
        A([Data &amp; <br>Problem Design]) ---&gt;|if ML helps solve problem| B
</code><button class="md-reader__btn md-reader__btn--copy" title="Expand side" style="width: 32px; height: 32px; padding: 7px; border-radius: 10px; border: none; outline: none; cursor: pointer; transition: background 0.1s ease 0s, color 0.1s ease 0s; backdrop-filter: blur(3px); background: none; color: rgba(88, 96, 105, 0.5);"><svg class="icon-copy" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 225 225"><path d="M9,189.78V98.22A26.22,26.22,0,0,1,35.22,72h91.56A26.22,26.22,0,0,1,153,98.22v91.56A26.22,26.22,0,0,1,126.78,216H35.22A26.22,26.22,0,0,1,9,189.78Zm18-85.65v79.74A14.13,14.13,0,0,0,41.13,198h79.74A14.13,14.13,0,0,0,135,183.87V104.13A14.13,14.13,0,0,0,120.87,90H41.13A14.13,14.13,0,0,0,27,104.13Z"></path><path d="M54,117h54a9,9,0,0,1,9,9h0a9,9,0,0,1-9,9H54a9,9,0,0,1-9-9h0A9,9,0,0,1,54,117Z"></path><rect x="45" y="153" width="72" height="18" rx="9"></rect><path d="M72,54V36.43A27.43,27.43,0,0,1,99.43,9h90.09A26.47,26.47,0,0,1,216,35.48v90.09A27.43,27.43,0,0,1,188.57,153H171a9,9,0,0,1-9-9h0a9,9,0,0,1,9-9h13.32A13.67,13.67,0,0,0,198,121.32V40.68A13.67,13.67,0,0,0,184.32,27H103.68A13.67,13.67,0,0,0,90,40.68V54a9,9,0,0,1-9,9h0A9,9,0,0,1,72,54Z"></path></svg><svg class="icon-success" t="1652613728920" viewBox="0 0 1024 1024" version="1.1" xmlns="http://www.w3.org/2000/svg" p-id="3776" xmlns:xlink="http://www.w3.org/1999/xlink" width="200" height="200"><path d="M939.75146667 218.688c-26.9984-26.99946667-70.77226667-26.99946667-97.77066667 0l-439.97333333 439.97226667-219.98613334-219.98613334c-26.99946667-26.99946667-70.77333333-26.99946667-97.77173333 0s-26.99946667 70.77333333 0 97.77066667l268.87146667 268.87146667c0.7776 0.77866667 1.53493333 1.49546667 2.27626666 2.16426666 27.1296 24.80746667 69.24053333 24.09066667 95.49546667-2.16426666l488.85653333-488.85653334c27.00053333-26.99946667 27.00053333-70.77333333 0.00106667-97.77173333z"></path></svg></button></pre><ul><li><strong>Data &amp; Problem Design</strong>: Choose machine learning to solve a problem when there is no other more straightforward approach and the data has sufficient quality.</li><li>1️⃣<span> </span><strong>Train</strong>: Train and evaluate ML models and choose the best performing one.</li><li>2️⃣<span> </span><strong>Deploy</strong>: Integrate the chosen model into the production environment (web service, module, embedded system, etc.)</li><li>3️⃣<span> </span><strong>Monitor</strong>: Capture the model’s performance in the production environment and define a threshold for an acceptable value.</li></ul><p>Depending on the use case, team skills, and established best practices, each of the life-cycle stages could be realized manually or with more automation support. MLOps is a practice that could support the maturity of the life-cycle iterations.</p><h2 id="%E2%9A%99%EF%B8%8F-machine-learning-operations-(mlops)"><a class="md-reader__head-anchor" href="https://raw.githubusercontent.com/ovokpus/mlops-learn/main/README.md#%E2%9A%99%EF%B8%8F-machine-learning-operations-(mlops)">#</a>⚙️ Machine Learning Operations (MLOps)</h2><p>MLOps brings DevOps principles to machine learning. It is a set of best practices to put ML models into production and automate the life-cycle.</p><p>MLOps could help to</p><ul><li>track model iterations and reproduce results reliably,</li><li>monitor model performance and deliver domain-specific metrics for ML,</li><li>and deliver models safely and automatically into production.</li></ul><h2 id="%F0%9F%93%88-mlops-maturity-model"><a class="md-reader__head-anchor" href="https://raw.githubusercontent.com/ovokpus/mlops-learn/main/README.md#%F0%9F%93%88-mlops-maturity-model">#</a>📈 MLOps Maturity Model</h2><p>The extent to which MLOps is implemented into a team or organization could be expressed as maturity. A framework for classifying different levels of MLOps maturity is listed below:</p>

Lvl |   | Overview | Use Case
-- | -- | -- | --
0️⃣ | No MLOps | ML process highly manualpoor cooperationlack of standards, success depends on an individual’s expertise | proof of concept (PoC)academic project
1️⃣ | DevOps but no MLOps | ML training is most often manual software engineers might help with the deploymentautomated tests and releases | bringing PoC to production
2️⃣ | Automated Training | ML experiment results are centrally tracked training code and models are version controlleddeployment is handled by software engineers | maintaining 2-3+ ML models
3️⃣ | Automated Model Deployment | releases are managed by an automated CI/CD pipelineclose cooperation between data and software engineersperformance of the deployed model is monitored, A/B tests for model selection are used | business-critical ML services
4️⃣ | Full MLOps Automated Operations | clearly defined metrics for model monitoringautomatic retraining triggered when passing a model metric’s threshold | use only when a favorable trade-off between implementation cost and increase in efficiency is likelyretraining is needed often and is repetitive (has potential for automation)

<p>A high maturity level is not always needed because it comes with additional costs. The trade-off between automated model maintenance and the required effort to set up the automation should be considered. An ideal maturity level could be picked based on the use case / SLAs and the number of models deployed.</p><p>If you want to read more on maturity, visit<span> </span><a href="https://docs.microsoft.com/en-us/azure/architecture/example-scenario/mlops/mlops-maturity-model">Microsoft’s MLOps maturity model</a>.</p><hr><h2 id="links"><a class="md-reader__head-anchor" href="https://raw.githubusercontent.com/ovokpus/mlops-learn/main/README.md#links">#</a>Links</h2><p><a href="https://github.com/ovokpus/mlops-learn/tree/main/01-intro">Introduction</a></p><hr><p><a href="https://github.com/ovokpus/mlops-learn/tree/main/02-experiment-tracking">Experiment Tracking</a></p><hr><p><a href="https://raw.githubusercontent.com/ovokpus/mlops-learn/main/README.md"></a></p></article></main><ul class="md-reader__side" style="transition: opacity 0.2s ease-out 0s, transform 0.2s ease-out 0s; color: rgb(255, 255, 255); font-family: &quot;Times New Roman&quot;; font-size: medium; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><li class="md-reader__side-h1 md-reader__side-li--active"><a title="Machine Learning Development Operations Learning Project" href="https://raw.githubusercontent.com/ovokpus/mlops-learn/main/README.md#machine-learning-development-operations-learning-project">Machine Learning Development Operations Learning Project</a></li><li class="md-reader__side-h2"><a title="Documents Participation in MLOps Zoomcamp" href="https://raw.githubusercontent.com/ovokpus/mlops-learn/main/README.md#documents-participation-in-mlops-zoomcamp">Documents Participation in MLOps Zoomcamp</a></li><li class="md-reader__side-h2"><a title="🎯 Steps in a Machine Learning Project" href="https://raw.githubusercontent.com/ovokpus/mlops-learn/main/README.md#%F0%9F%8E%AF-steps-in-a-machine-learning-project">🎯 Steps in a Machine Learning Project</a></li><li class="md-reader__side-h1"><a title="🗒 What is MLOps?" href="https://raw.githubusercontent.com/ovokpus/mlops-learn/main/README.md#%F0%9F%97%92-what-is-mlops%3F">🗒 What is MLOps?</a></li><li class="md-reader__side-h2"><a title="🔁 ML Model Life-Cycle" href="https://raw.githubusercontent.com/ovokpus/mlops-learn/main/README.md#%F0%9F%94%81-ml-model-life-cycle">🔁 ML Model Life-Cycle</a></li><li class="md-reader__side-h2"><a title="⚙️ Machine Learning Operations (MLOps)" href="https://raw.githubusercontent.com/ovokpus/mlops-learn/main/README.md#%E2%9A%99%EF%B8%8F-machine-learning-operations-(mlops)">⚙️ Machine Learning Operations (MLOps)</a></li><li class="md-reader__side-h2"><a title="📈 MLOps Maturity Model" href="https://raw.githubusercontent.com/ovokpus/mlops-learn/main/README.md#%F0%9F%93%88-mlops-maturity-model">📈 MLOps Maturity Model</a></li><li class="md-reader__side-h2"><a title="Links" href="https://raw.githubusercontent.com/ovokpus/mlops-learn/main/README.md#links">Links</a></li></ul><!--EndFragment-->
</body>
</html>
[#](https://raw.githubusercontent.com/ovokpus/mlops-learn/main/README.md#machine-learning-development-operations-learning-project)Machine Learning Development Operations Learning Project
[#](https://raw.githubusercontent.com/ovokpus/mlops-learn/main/README.md#documents-participation-in-mlops-zoomcamp)Documents Participation in MLOps Zoomcamp
When you are designing a machine learning system, your job doesn’t end with building the model—and achieving a high accuracy score and a low validation error! For the model to be actually helpful—you will have to consider deploying it, and also ensure that the model’s performance does not degrade over time. And MLOps is a set of best practices for putting machine learning models into production.

image

[#](https://raw.githubusercontent.com/ovokpus/mlops-learn/main/README.md#%F0%9F%8E%AF-steps-in-a-machine-learning-project)🎯 Steps in a Machine Learning Project
The various stages in a machine learning project can be broadly captured in the following three steps:

Design: In the design step, you are considering the problem at hand—to decide whether or not you’ll need a machine learning algorithm to achieve the objective.
Train: Once you decide on using a machine learning algorithm, you train the model and optimize its performance on the validation dataset.
Operate: The operate state captures the performance of the model after it’s deployed. Some of the questions that you’ll answer throughout the course, include:
If the performance of the model degrades, can you retrain the model in a cost-effective manner?
How do you ensure that the deployed model performs as expected—that is, how do you monitor the model’s performance in production?
What are the challenges associated with monitoring ML models?
[#](https://raw.githubusercontent.com/ovokpus/mlops-learn/main/README.md#%F0%9F%97%92-what-is-mlops%3F)🗒 What is MLOps?
When machine learning (ML) is used to solve a business problem, one could argue that delivering the model output to the end-user in a reliable way is an integral part of the machine learning process.

[#](https://raw.githubusercontent.com/ovokpus/mlops-learn/main/README.md#%F0%9F%94%81-ml-model-life-cycle)🔁 ML Model Life-Cycle
For a clearer picture, we can look at a life-cycle of a machine learning model:

flowchart LR
    subgraph ML Model
        D([Monitor]) -.->|retrain when performance drops| B([1. Train])
        B --> C([2. Deploy])
        C --> D([3. Monitor])
        end
        A([Data & 
Problem Design]) --->|if ML helps solve problem| B

Data & Problem Design: Choose machine learning to solve a problem when there is no other more straightforward approach and the data has sufficient quality.
1️⃣ Train: Train and evaluate ML models and choose the best performing one.
2️⃣ Deploy: Integrate the chosen model into the production environment (web service, module, embedded system, etc.)
3️⃣ Monitor: Capture the model’s performance in the production environment and define a threshold for an acceptable value.
Depending on the use case, team skills, and established best practices, each of the life-cycle stages could be realized manually or with more automation support. MLOps is a practice that could support the maturity of the life-cycle iterations.

[#](https://raw.githubusercontent.com/ovokpus/mlops-learn/main/README.md#%E2%9A%99%EF%B8%8F-machine-learning-operations-(mlops))⚙️ Machine Learning Operations (MLOps)
MLOps brings DevOps principles to machine learning. It is a set of best practices to put ML models into production and automate the life-cycle.

MLOps could help to

track model iterations and reproduce results reliably,
monitor model performance and deliver domain-specific metrics for ML,
and deliver models safely and automatically into production.
[#](https://raw.githubusercontent.com/ovokpus/mlops-learn/main/README.md#%F0%9F%93%88-mlops-maturity-model)📈 MLOps Maturity Model
The extent to which MLOps is implemented into a team or organization could be expressed as maturity. A framework for classifying different levels of MLOps maturity is listed below:

Lvl		Overview	Use Case
0️⃣	No MLOps	
ML process highly manual
poor cooperation
lack of standards, success depends on an individual’s expertise
 
proof of concept (PoC)
academic project
1️⃣	DevOps but no MLOps	
ML training is most often manual 
software engineers might help with the deployment
automated tests and releases
 
bringing PoC to production
2️⃣	Automated Training	
ML experiment results are centrally tracked 
training code and models are version controlled
deployment is handled by software engineers
 
maintaining 2-3+ ML models
3️⃣	Automated Model Deployment	
releases are managed by an automated CI/CD pipeline
close cooperation between data and software engineers
performance of the deployed model is monitored, A/B tests for model selection are used
business-critical ML services
4️⃣	Full MLOps Automated Operations	
clearly defined metrics for model monitoring
automatic retraining triggered when passing a model metric’s threshold
 
use only when a favorable trade-off between implementation cost and increase in efficiency is likely
retraining is needed often and is repetitive (has potential for automation)
A high maturity level is not always needed because it comes with additional costs. The trade-off between automated model maintenance and the required effort to set up the automation should be considered. An ideal maturity level could be picked based on the use case / SLAs and the number of models deployed.

If you want to read more on maturity, visit [Microsoft’s MLOps maturity model](https://docs.microsoft.com/en-us/azure/architecture/example-scenario/mlops/mlops-maturity-model).

[#](https://raw.githubusercontent.com/ovokpus/mlops-learn/main/README.md#links)Links
[Introduction](https://github.com/ovokpus/mlops-learn/tree/main/01-intro)

[Experiment Tracking](https://github.com/ovokpus/mlops-learn/tree/main/02-experiment-tracking)


[Machine Learning Development Operations Learning Project](https://raw.githubusercontent.com/ovokpus/mlops-learn/main/README.md#machine-learning-development-operations-learning-project)
[Documents Participation in MLOps Zoomcamp](https://raw.githubusercontent.com/ovokpus/mlops-learn/main/README.md#documents-participation-in-mlops-zoomcamp)
[🎯 Steps in a Machine Learning Project](https://raw.githubusercontent.com/ovokpus/mlops-learn/main/README.md#%F0%9F%8E%AF-steps-in-a-machine-learning-project)
[🗒 What is MLOps?](https://raw.githubusercontent.com/ovokpus/mlops-learn/main/README.md#%F0%9F%97%92-what-is-mlops%3F)
[🔁 ML Model Life-Cycle](https://raw.githubusercontent.com/ovokpus/mlops-learn/main/README.md#%F0%9F%94%81-ml-model-life-cycle)
[⚙️ Machine Learning Operations (MLOps)](https://raw.githubusercontent.com/ovokpus/mlops-learn/main/README.md#%E2%9A%99%EF%B8%8F-machine-learning-operations-(mlops))
[📈 MLOps Maturity Model](https://raw.githubusercontent.com/ovokpus/mlops-learn/main/README.md#%F0%9F%93%88-mlops-maturity-model)
[Links](https://raw.githubusercontent.com/ovokpus/mlops-learn/main/README.md#links)