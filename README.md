## Task-1-Choose a Business Domain
Retail Industry
The retail sector handles large volumes of products, customers, transactions, and inventory every day. AI can improve efficiency, reduce losses, and enhance customer experience.

## Task 2: Define the Business Problem
## Business Problem
Retail stores frequently face inventory management issues, especially related to out-of-stock products, incorrect shelf placement, and manual stock monitoring.
The proposed AI solution is an AI-powered Smart Shelf Monitoring System using Computer Vision.
The system automatically monitors retail shelves through cameras and detects:
Empty shelves
Low stock levels
Misplaced products
Incorrect pricing labels

## Stakeholders / Users
Store managers
Inventory management teams
Retail staff
Customers
Supply chain teams
Current Manual Process

## Current manual process
Currently, store employees:
Walk through aisles manually
Check shelf stock visually
Record missing or misplaced items
Update inventory systems manually

## Limitations of Current Process
It is time-consuming, human errors are common, delayed restocking, high labor cost, poor customer experience due to unavailable products, difficult to monitor large stores continuously.

## Task 3: Identify the AI Task Type
AI Task Type
Object Detection (Computer Vision)

Object detection allows the AI system to:
Detect products on shelves
Count product quantities
Identify empty spaces
Recognize misplaced items
Unlike simple image classification, object detection can identify:
What object exists
Where the object is located
This is essential for retail shelf monitoring.

## Task 4: Data Requirement Plan
## Type of Data Needed
Shelf images and video feeds-Unstructured
Product images-Unstructured
Inventory records-	Structured
Product label information-Structured

## Input Features
Shelf image pixels
Product shape
Product packaging color
Shelf position
Product barcode/label
Product quantity
Target Variable / Labels
Product category
Product location coordinates
Stock level
Empty shelf indicator
Misplaced product indicator

## Data Collection Method
CCTV cameras installed in stores
Shelf cameras
Inventory management systems
Product catalogs

## Data Quality Risks
Poor lighting conditions
Blurry images
Occluded products
Incorrect image labeling
Camera angle variations
Imbalanced product categories

## Task 5: Model Recommendation
Recommended Model
Convolutional Neural Network (CNN)-based Object Detection Model

Suggested architectures:
YOLO (You Only Look Once)
Faster R-CNN
SSD (Single Shot Detector)

Why This Model is Appropriate
CNN Advantages-
CNNs are excellent for:
Image processing
Pattern recognition
Feature extraction

YOLO is ideal because:
Real-time detection
High speed
Good accuracy
Suitable for live retail environments

## Task 6: Evaluation Plan
## Technical Metrics
Metric-Purpose
Accuracy-Correct detections
Precision-Reduces false alarms
Recall-Detects missing products
mAP(Mean Average Precision)-Object detection quality
F1-Score-Balance between precision and recall

## Business Metrics
Reduction in out-of-stock incidents
Increase in shelf availability
Faster restocking time
Reduced labor cost
Improved customer satisfaction
Increased sales revenue

## Possible Failure Cases
Incorrect product detection
Similar packaging confusion
Hidden products behind others
Camera malfunction
Poor lighting conditions

## Human Review / Validation Process
Staff verify AI alerts before restocking
Random manual audits
Human override system for corrections
Continuous retraining using reviewed data

## Task 7: Responsible AI Considerations
Bias in Data-If training data mostly contains certain product types, specific shelf layouts, particular lighting conditions,the model may perform poorly in other stores.

Mitigation includes using diverse datasets, multiple store environments, incorrect predictions

## False detections may:
Trigger unnecessary restocking
Miss actual stock shortages
Mitigation
Human verification process
Confidence score thresholds

## Privacy Concerns 
Includes cameras may accidentally capture customers or employees.
Mitigation
Blur faces automatically
Use shelf-focused camera angles
Follow data protection policies

Over-Reliance on AI-Staff may depend completely on AI outputs.
Mitigation
Keep human oversight
Use AI as decision support, not replacement

Impact on Users-Employees may fear job replacement.
Mitigation
Position AI as an assistant tool
Reskill staff for higher-value tasks
Need for Human Oversight

## Human supervision is necessary for:
Error correction
Exceptional situations
Model retraining
Compliance monitoring