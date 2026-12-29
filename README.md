# FoodFlow AI

FoodFlow AI helps a hostel mess see which food comes back uneaten, why, and how much to cook the next day.

![Leftover Waste Tracker page, showing demo data](docs/dashboard.png)

*The screenshot shows generated demo data, not measurements from a real kitchen.*

## How it works

1. **Plate scan.** You upload or take a photo of a returned tray. A YOLOv8 model finds the dishes, and the app estimates the leftover grams from the size of each box.
2. **Diner feedback.** A QR code at the return counter opens a phone form where students say why they left food: portion too big, too spicy, not hungry and so on.
3. **Cooking plan.** For each dish on tomorrow's menu, the app suggests a quantity based on past attendance, past leftovers and calendar events such as exams or holidays.
4. **Cost of waste.** Leftovers are converted into rupees, calories, protein and CO₂e.

The dashboard also has a weekly menu, an event calendar, a comparison between kitchens and rule-based suggestions, such as cutting a portion size.

## The detection model

I fine-tuned YOLOv8 nano on a South Indian food tray dataset from Roboflow, at 320 px on a CPU. It knows 14 dishes: rice, sambar rice, curd rice, biryani, rasam, curry, potato curry, green curry, chicken, egg, salad, bonda, chips and sweet.

| Validation metric | Score |
|---|---|
| mAP50 | 0.85 |
| mAP50-95 | 0.69 |
| Precision | 0.90 |
| Recall | 0.78 |

These figures are stored in the checkpoint, `runs/detect/train-south-indian/weights/best.pt`.

## Run it locally

```bash
git clone https://github.com/Rushikesh-Bolusani/FoodFlow_AI.git
cd FoodFlow_AI
python -m venv venv
venv\Scripts\activate          # Windows
# source venv/bin/activate     # macOS or Linux
pip install -r requirements.txt
python scripts/start_app.py
```

The first start fills a SQLite database with 36 days of demo data.

- Dashboard: http://localhost:8501
- API docs: http://localhost:8000/docs

To use Docker instead, run `docker compose up --build`.

## Known limits

- Leftover weight is a rough estimate from box size. Nothing is weighed.
- When the model finds no dish, the app still guesses: it reports the first dish in the database at a fixed 88% confidence. A blank image comes back as 150 g of steamed rice, so check a scan before saving it.
- The cooking plan uses averages and fixed adjustments. It is not a trained forecasting model.

## Project layout

| Folder | Contents |
|---|---|
| `backend/` | FastAPI routes, database models, detection service and demo data |
| `dashboard/` | Streamlit dashboard |
| `forecasting/` | Cooking quantity calculation |
| `feedback_form/` | Phone pages for feedback and scanning |
| `scripts/` | Dataset preparation, training, QR code and startup |

## License

[MIT](LICENSE)
