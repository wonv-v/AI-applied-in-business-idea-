# ResFlow AI
**End-to-End Restaurant Operation Automation via Fine-Tuned LLMs**

**Project Type:** Individual Project (System Design & Architecture)  
**Role:** Product Manager & System Architect  
**Keywords:** MIS, AI/LLM Fine-tuning, Supply Chain Automation, Predictive Analytics

---

## 1. Executive Summary
ResFlow AI is an integrated restaurant management solution designed to bridge the data gap between **front-of-house (customer ordering)** and **back-of-house (inventory & logistics)**.

- Leverages **Fine-tuned Large Language Models (LLMs)** to convert unstructured natural language orders into structured data for POS systems.  
- Connects this data to a **real-time inventory management system**, automating stock deduction, calculating loss rates, and forecasting supply chain needs using predictive analytics.

---

## 2. Problem Statement
Current F&B systems operate in silos, causing three major inefficiencies:

- **Operational Bottlenecks:** Traditional POS interfaces struggle with complex/customized orders → long wait times, entry errors.  
- **Data Disconnect:** Front-end sales data rarely syncs in real-time with back-end inventory → stock-outs or over-ordering.  
- **High Waste Rates:** Inventory decisions are intuition-based → significant food waste, increased COGS.

---

## 3. System Architecture & Solution

### 3.1 High-Level Data Flow
User Voice Input → AI Processing → Human Verification → POS Entry → Cloud Database → Inventory Dashboard

### 3.2 Core Modules

#### Module A: AI Ordering Agent (Front-End)
- **Technology:** Speech-to-Text (STT) + Fine-tuned LLM  
- **Function:**  
  - Listens to customer orders (Kiosk mic or counter)  
  - Understands context ("less spicy", "drink first")  
  - Converts into **structured JSON** for POS  

- **Human-in-the-Loop:** Staff confirms parsed order with **one-click verification** to avoid AI hallucinations  
- **Geo-Aware Menu Filtering:** Uses **RAG + GPS** to dynamically filter menus per branch  

#### Module B: Smart Inventory & Logistics (Back-End)
- **BOM-Based Deduction:** Deducts exact ingredient amounts when an order is sold  
- **Inbound & Loss Tracking:**  
  - **Inbound:** Barcode scanning updates stock and expiration dates  
  - **Usage/Loss:** Staff scans items before opening or discarding → calculates precise loss rate  

#### Module C: Predictive Decision Support (Analytics)
- **Demand Forecasting:** Historical sales + weather + calendar events  
- **Decision Support:** Provides actionable insights (e.g., forecast noodle soup demand ↑20% due to rain → suggest +5kg noodles order)  

---

## 4. Business Impact & Value Proposition

| Metric | Expected Improvement | Business Value |
|--------|-------------------|----------------|
| Order Processing Speed | 30% Faster | Higher table turnover, better customer satisfaction |
| Inventory Accuracy | 95%+ | Prevents theft, reduces stock counting time |
| Food Waste (Loss) | 15% Reduction | Lowers COGS, increases net profit |
| Scalability | High | Multi-language AI enables international staff hiring |

---

## 5. Technical Implementation Roadmap

### Phase 1: Prototype Development (Current Focus)
- **Objective:** Build Python-based MVP for AI Ordering Agent  
- **Stack:** Python, OpenAI API (GPT-4o), JSON  
- **Tasks:**  
  - Curate restaurant conversation logs dataset  
  - Fine-tune LLM to output strict JSON schemas for POS  
  - Implement location-based menu availability logic  

### Phase 2: Database & Backend Design
- **Objective:** Link Orders, Recipes, and Inventory  
- **Stack:** SQL (PostgreSQL / MySQL)  
- **Tasks:**  
  - Design ERD for Menu_Items, Ingredients, BOM_Recipes, Transaction_Logs  
  - Implement "Auto-Deduction" logic upon order confirmation  

### Phase 3: Hardware Integration & Logistics
- **Objective:** Connect digital system to physical operations  
- **Stack:** IoT (Barcode Scanners), Tablet Interface  
- **Tasks:**  
  - Simulate inbound workflow using barcode scanning APIs  
  - Develop dashboard for Daily Loss Rate and Order Recommendations  

---

## 🛠 Technical Logic (Conceptual)

### A. Sample JSON Output (AI to POS)
*The following represents the target data structure the Fine-tuned LLM will generate:*

```json
{
  "order_id": "ORD-20250615-001",
  "location_id": "WA-PASCO-04",
  "timestamp": "2025-06-15T12:30:00",
  "items": [
    {
      "menu_id": 101,
      "name": "Spicy Pork Bulgogi",
      "quantity": 1,
      "modifications": {
        "spicy_level": 1,
        "exclude_ingredients": ["onions"]
      }
    },
    {
      "menu_id": 502,
      "name": "Cold Brew Coffee",
      "quantity": 1,
      "modifications": {
        "ice": "extra"
      }
    }
  ]
}
```

### B. Inventory Deduction Logic (Pseudocode)
*The logic for calculating real-time inventory based on BOM:*

```python
def process_order(order_json):
    for item in order_json['items']:
        # Retrieve recipe (BOM) for the menu item
        recipe = get_recipe_by_id(item['menu_id']) 
        
        for ingredient in recipe['ingredients']:
            # Calculate total required amount
            amount_to_deduct = ingredient['amount_per_serving'] * item['quantity']
            
            # Update Database
            update_inventory(
                ingredient_id=ingredient['id'], 
                quantity_change=-amount_to_deduct
            )
            
            # Check for re-order level
            if current_stock < reorder_threshold:
                trigger_alert("Low Stock: " + ingredient['name'])
```

---

## 📝 Author’s Note & Project Scope

This portfolio is presented by an **Information Systems (IS) student** to envision a concrete example of how AI can bridge the gap between manual labor and full automation in a real-world business setting.

The primary goal of this document is to demonstrate the **strategic application of AI**—specifically how it can effectively replace repetitive human tasks and optimize decision-making processes in the service industry—rather than to showcase a fully implemented software product. This project focuses on **System Analysis and Design (SAD)** and business process reengineering.

> *Disclaimer: While the strategic vision, system architecture, and business logic are original concepts, specific technical examples (including code pseudocode and JSON structures) were refined with the *assistance of Generative AI** to ensure technical feasibility and clarity.*
