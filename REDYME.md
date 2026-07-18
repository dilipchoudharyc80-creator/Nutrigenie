# NutriGenie AI 🥗🤖

**AI-Powered Multi-Agent Nutrition Assistant**

NutriGenie AI is an intelligent nutrition assistant built using **IBM watsonx Orchestrate, IBM Granite Models, Langflow, and Retrieval-Augmented Generation (RAG)**. It provides personalized diet plans, nutrition insights, meal tracking, and preventive health recommendations through a collaborative multi-agent architecture.

---

# 📌 Problem Statement

Maintaining a healthy diet is challenging due to scattered nutrition information, poor meal planning, and lack of personalized guidance.

NutriGenie AI solves this problem by delivering evidence-based nutrition recommendations, food analysis, and health insights tailored to each user.

---

# 🚀 Features

### 🥗 Personalized Diet Planning
- Weight loss plans
- Muscle gain diets
- Weight maintenance
- Vegetarian & Vegan diets
- Allergy-aware recommendations
- Culture-based meal plans

### 🍎 Nutrition Knowledge Agent
- Food nutrition lookup
- Calories
- Protein
- Carbohydrates
- Fat
- Vitamins
- Minerals
- Fiber
- Ingredient information

### ❤️ Health Advisory Agent
- Diabetes-friendly diet
- Heart-healthy diet
- Hypertension recommendations
- Cholesterol management
- Lifestyle improvement tips
- Preventive healthcare suggestions

### 📊 Food Log & Feedback Agent
- Meal tracking
- Nutrition analysis
- Daily calorie calculation
- Weekly nutrition reports
- Progress monitoring

### 📚 RAG Knowledge Base
- USDA Food Database
- Indian Food Composition Tables (IFCT)
- WHO Nutrition Guidelines
- FSSAI Dietary Guidelines
- Healthy Recipes
- Disease-specific Diet Knowledge

### 📈 Dashboard
- Calories Intake
- Protein Intake
- Carbohydrates
- Fat Intake
- Vitamins & Minerals
- Water Intake
- BMI Tracking
- Weekly Progress
- Health Score

---

# 🏗 Architecture

User
↓
IBM Orchestrate
↓
Intent Detection & Task Routing
↓
Nutrition Knowledge Agent
↓
Diet Recommendation Agent
↓
Health Advisory Agent
↓
Food Log & Feedback Agent
↓
RAG Knowledge Layer
↓
IBM Granite Foundation Model
↓
Analytics Dashboard
↓
Personalized Response

---

# 🤖 Multi-Agent System

## 1. Nutrition Knowledge Agent
Responsible for retrieving trusted nutrition information using RAG.

Functions:
- Nutrition lookup
- Calories
- Macronutrients
- Vitamins
- Minerals
- Food facts

---

## 2. Diet Recommendation Agent

Creates personalized meal plans based on:
- Age
- Height
- Weight
- BMI
- Fitness goals
- Allergies
- Medical conditions
- Food preferences

---

## 3. Health Advisory Agent

Provides preventive health guidance including:
- Diabetes diet
- Heart health
- Cholesterol management
- Blood pressure diet
- Healthy lifestyle recommendations

---

## 4. Food Log & Feedback Agent

Tracks meals and provides:
- Daily nutrition summary
- Calorie estimation
- Protein intake
- Nutrient deficiency analysis
- Weekly reports

---

# 🧠 IBM AI Technologies

- IBM watsonx Orchestrate
- IBM Granite Models
- IBM Langflow
- Retrieval-Augmented Generation (RAG)

---

# 📚 Knowledge Sources

- USDA FoodData Central
- WHO Nutrition Guidelines
- FSSAI Dietary Guidelines
- Indian Food Composition Tables (IFCT)
- Healthy Recipes Database
- Vitamins & Minerals Database

---

# 💻 Technology Stack

## Frontend
- React.js
- Next.js
- Tailwind CSS
- Chart.js

## Backend
- FastAPI
- Python

## AI
- IBM Granite Models
- IBM watsonx Orchestrate
- IBM Langflow
- RAG Pipeline

## Database
- PostgreSQL
- MongoDB

## Vector Database
- ChromaDB / Milvus

## Cloud
- IBM Cloud

---

# 🎯 Example Questions

- Create a vegetarian meal plan for weight loss.
- Suggest a high-protein diet for muscle gain.
- Analyze the nutrition of paneer.
- Recommend a diabetes-friendly meal plan.
- Calculate calories for today's meals.
- What foods are rich in Vitamin D?
- Compare brown rice and white rice.
- Suggest a healthy breakfast under 400 calories.
- Generate a weekly grocery list.
- Track my meal and provide nutrition insights.

---

# 📊 Expected Benefits

- Personalized nutrition guidance
- Better dietary decisions
- Improved health awareness
- Preventive healthcare
- Accurate nutrition retrieval
- Easy meal tracking
- Better lifestyle management

---

# 🔮 Future Enhancements

- Food image recognition
- Barcode scanner
- Voice-based meal logging
- Smart grocery planner
- Wearable device integration
- AI nutrition score
- Multilingual support
- Mobile application

---

# 👨‍💻 Developed For

IBM watsonx Hackathon

Powered by:

- IBM watsonx Orchestrate
- IBM Granite Models
- IBM Langflow
- Retrieval-Augmented Generation (RAG)

---

## 📄 License

This project is developed for educational and hackathon purposes.
