# IAT360-NLP-PROJECT
Group 17 Eval 

# December 2:
Checks whether fine-tuning actually helped: base Qwen vs our fine-tuned Qwen, same sentences, same prompt
in Marielle_Evaluation.ipynb

### What it tests
ASSET (359 sentences with 10 human simplifications each): SARI + Flesch-Kincaid grade
Our 4 documents (40 sentences each): Flesch-Kincaid grade + hand ratings (proposed, see below)

### Done so far
- Eval notebook. It saves every output to CSV, so scoring and charts never re-run the model
- Base Qwen on all 359 ASSET sentences (~5 min on a free T4)
- My 40 sentences from SFU Policy S10.01 + base Qwen on them
- Scoring + first charts

### Base Qwen results so far:
- ASSET reading grade: 11.6 → 8.8 (human simplifications: 8.4)
- SFU policy reading grade: ~18 → ~12.8
- ASSET SARI: 45.3

### What changed from og notebook:
- Scores all 359 ASSET sentences, not 50
- Saves outputs so nothing has to be re-run
- Cleaner way of pulling the model's answer out of its output

### What I need:
- the remaining 40 sentences from everyone as a CSV with columns (docs, sent_id, original, section) with one senteces per row in 'original'
- the trained qwen
- the hand rated senteces (rated from 1 - 5?)

### The planned next TO DO:
- Run the other 3 documents
- Fine-tuned run (~10 min once I have the adapter)
- Ratings + final chart
