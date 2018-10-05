# Curriculum Editor
The curriculum editor is used to customize/create a curriculum 

#  SubComponents:
* **create-curriculum:** Creating and persisting weeks and days for a particular curriculum. 
* **create-version:** Creates a curriculum object and persists to DB. 
* **curriculum-day:** Manage topics and subtopics for a given day, drag and drop functionality. 
* **curriculum-view:** onWeekChange() to align the curriculum week
* **curriculum-week:** onDayChange() to align the day view
* **topic pool:** Add, Delete, and Search for topics

# Associated Models:
* **curriculum**
* **curriculum-day**
* **curriculum-week**
* **topic**
* **day-subtopic**
* **subtopic**
	
# Associated Services: 
* **curriculum-day service**
* **curriculum-week service**
* **curriculum service**
* **day subtopic**
* **service subtopic service**
* **topic service**

# Methods
