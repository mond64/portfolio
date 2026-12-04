# Lab 10 - Working with Google cloud services

Course ICT6001, group SIS-2618, Taranenko Danil, variant 1: "Survey on digital habits of the students".

## Links

- Google Colab notebook (pandas + matplotlib, Drive mount, system commands):
  https://colab.research.google.com/drive/1ZMHZi5ZvoO6TWOdhuw-Ptf5Gyu4nyXb3
- Data: anonymous Google Form with 11 responses, exported from Google Sheets as `digital_habits_responses.csv`.

## Results of the survey

| Indicator | Value |
|---|---|
| Responses | 11 |
| Average time on the smartphone | 5.4 h per day |
| Average difficulty to study 30 min without the phone (1-5) | 3.3 |
| Highest average screen time by main device | Smartphone users, 8.0 h |

## Cloud service models

| Model | What the provider manages | What the user manages | Example from this lab |
|---|---|---|---|
| IaaS | Hardware, network, virtualization | OS, runtime, applications, data | Google Compute Engine; GitHub Codespaces is close to it (own Linux VM: 2 cores, 8 GB RAM) |
| PaaS | Hardware, OS, runtime, scaling | Code and data | Google Colab (ready Python runtime with CPU/GPU) |
| SaaS | Everything up to the application | Only own data and access settings | Google Drive, Docs, Forms, Sheets |

## Files

- `README.md` - this description.
