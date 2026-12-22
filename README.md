-> GroupDNA – Your WhatsApp Group Chat, Decoded

GroupDNA is a Python-based WhatsApp group chat analyser that studies messaging patterns, activity timings, word frequency and group member personalities.

==> Project Description
This project analyses a synthetic WhatsApp chat dataset named `hostel_bois.txt`, containing 3,174 messages from six participants over a period of 60 days.
The main aim is to understand how people communicate in a group and identify interesting patterns using Python programming.

==> Features
1. **Chat Parser:** Reads the WhatsApp chat export and separates normal messages, media messages, deleted messages and system messages.
2. **Group Overview:** Displays total messages, participants, date range and individual message counts.
3. **Word Frequency:** Finds the most frequently used words in the group and by each participant.
4. **Activity Heatmap:** Uses NumPy to display the activity of each participant across 24 hours.
5. **Response Time Analysis:** Calculates average response times and identifies the longest silent streaks.
6. **Personality Detection:** Uses scoring methods to identify eight possible group personalities.
7. **Final Report:** Combines the results into one organised GroupDNA report.
 
==> Technologies Used
- Python
- NumPy
- Google Colab
- Dictionaries, lists, loops and string operations
- Datetime module

==> Project Constraints
The project was developed using Python fundamentals and NumPy.
The following were not used:
- Pandas
- Matplotlib
- collections.Counter
- Regular expressions
A custom dictionary-based counting method was used for word frequency analysis.
==> Dataset Results
The dataset contains 3,174 messages and six participants.
The personality results were:
- Aman – The Night Owl
- Karan – The Storyteller
- Neha – The Drama Queen
- Priya – The Group Mom
- Rahul – The Spammer
- Vikas – The Ghost
Vikas had the longest silent streak, while Rahul had the fastest average response time.

==> Conclusion
This project demonstrates how basic Python programming concepts can be used to analyse text data and discover communication patterns without relying on large data-analysis libraries.

This project demonstrates how basic Python programming concepts can be used to analyse text data and discover communication patterns without relying on large data-analysis libraries.
