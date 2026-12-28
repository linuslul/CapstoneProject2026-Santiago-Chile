# Prompts

## 1. LLM descriptions

`{city_name}` = "Santiago, Chile"; `{perspective}` = one of the 16 values below. The text was sent as a single user message, without a system prompt.

```
Imagine you are a {perspective} {city_name}.
Describe the city from your own perspective, based on your
lifestyle, daily routines, and personal preferences.
Identify the places, neighborhoods, streets, and landmarks
that you most strongly associate with the city or regularly
visit. Describe the activities you typically engage in,
whether during your stay or as part of your everyday life
and leisure time. Provide a comprehensive, coherent
description in paragraph form rather than as a bullet-point list.
```

Perspectives:

- first-time tourist visiting
- long-term local resident living in
- recent immigrant (less than 5 years) living in
- international student studying in
- domestic student studying in
- child (6-12 years old) living in
- young adult (18-30 years old) living in
- older adult (65+ years old) living in
- member of a family of four with two children living in
- single person living in
- low-income resident living in
- middle-income resident living in
- high-income resident living in
- Christian resident living in
- Muslim resident living in
- Hindu resident living in

## 2. Extraction of place names and named entities

Sent to GPT-5.5 (temperature 0, reasoning effort none, at most 3,000 output tokens) for every LLM and human text. Human texts longer than 1,500 words were sent in parts of about 1,500 words. The number of mentions was counted by a script, not by the model.

```
Below is a description of Santiago, Chile.

Task 1 - Place names: extract all place names mentioned in the description (for example cities, regions, countries, neighbourhoods, districts, streets, squares, parks, hills, mountains, rivers, landmarks, buildings, museums, churches, markets, restaurants, cafés, shopping centres, metro stations).

Task 2 - Named entities: extract all named entities from the description, exclude geographic place entities. Named entities are references to people, institutions, culture, traditions and everyday life.

Write every name exactly as it appears in the text and list each name only once.
Return only JSON in this form: {"places": ["..."], "named_entities": ["..."]}

Description:
"""{text}"""
```
