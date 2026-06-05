# NLP Topic Modelling on PureGym Customer Reviews

## Business Problem
Understanding what drives negative customer experiences is critical for gym
operators seeking to improve retention and satisfaction. This project applies
NLP topic modelling techniques to 39,923 customer reviews (Google + Trust Pilot)
from PureGym to surface recurring complaints and generate actionable business insights.

## Methods Used
- Data cleaning and preprocessing of negative reviews across two datasets
- BERTopic modelling across four variants:
  - All negative reviews
  - Location-filtered (30 highest complaint volume sites)
  - Anger-classified reviews (via HuggingFace emotion classifier)
  - LLM-simplified reviews (each review reduced to 3 topics via Phi-4 mini)
- LDA topic modelling via Gensim for comparison
- Phi-4 mini LLM used to generate actionable business recommendations from review themes

## Technologies Used
- Python, BERTopic, Gensim, HuggingFace Transformers, Phi-4 mini, pandas, matplotlib

## Results Achieved
- Ventilation/air conditioning was the most frequently cited complaint across all models
- Location-filtered modelling isolated recurring systemic issues (staff, equipment,
  parking) by removing location-specific noise
- Angry reviews clustered more tightly around gym equipment and rude staff as
  primary grievances
- LDA corroborated BERTopic findings, highlighting equipment and staff as
  the most interrelated and dominant themes
- Phi-4 mini generated six concrete recommendations covering facility maintenance,
  staff training, membership clarity, environmental comfort, accessibility, and
  technology integration