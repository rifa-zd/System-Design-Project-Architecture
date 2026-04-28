# BPMN  Gallery

This folder contains the Business Process Model (BPMN 2.0) diagrams for various project workflows.


## DevOps: CI/CD Pipeline

**Architecture Reference:**
> This model implements the architecture from [Automatically build CI/CD pipelines and Amazon ECS clusters for microservices using AWS CDK](https://docs.aws.amazon.com/prescriptive-guidance/latest/patterns/automatically-build-ci-cd-pipelines-and-amazon-ecs-clusters-for-microservices-using-aws-cdk.html) 

*   **As-Is:** Current state CI/CD pipeline modeled based on the [reference architecture](https://docs.aws.amazon.com/images/prescriptive-guidance/latest/patterns/images/pattern-img/05ac2cad-408e-433f-8150-0a2b71f63cfd/images/6fa3dbef-88de-4b3f-ae41-dfa90256a058.png)

![As-Is Pipeline](./as-is%20of%20CI-CD%20pipeline.svg)


*   **To-Be:** Greener CI/CD pipeline optimized for reduced carbon footprint **(Green Computing course project)**

![To-Be Pipeline](./AWS%20Ci-CD.svg)




## E-Commerce: Order-to-Cash (O2C)

A model mapping the interaction between the **Customer** and **Seller** pools - from order placement to payment.

**Academic Reference:**
> This model is based on [A BPMN-based Amazon on-line shopping IOBP with temporal constraints](https://www.researchgate.net/figure/A-BPMN-based-Amazon-on-line-shopping-IOBP-with-temporal-constraints_fig1_350042350?fbclid=IwZXh0bgNhZW0CMTAAYnJpZBExRk1CZEQweFpRbGdzZWhKc3NydGMGYXBwX2lkEDIyMjAzOTE3ODgyMDA4OTIAAR67fGSZaSHJYDqjsR63HgoYlDn1ibVDbjCv9Py5C6kmFMqU-n45_yJ8S5UGlw_aem_iMDb8eeUoogyfKsOXxOC6g)

**Process Flow:**
![Order to Cash](./Order-to-Cash%20(O2C).svg)

---

## Usage
* **Edit:** Import the `.bpmn` source files into [bpmn.io](https://bpmn.io) or **Camunda Modeler**
* **Reference:** BPMN element definitions and syntax based on [bpmn Cheatsheets](https://camunda.com/bpmn/)

