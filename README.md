## Preview
<p align="center">
  <img width="1920" height="1551" alt="dashboard" src="https://github.com/user-attachments/assets/aa89188a-e84d-4416-8aeb-fb33d501930e" />
</p>

</details>

## Dataset
| No   | Periode    | Inflasi (%) | Suku Bunga (%) | Kurs (IDR/USD) | Minyak (USD/barel) | Emas (IDR/gram) |
|:----:|:-----------|------------:|---------------:|---------------:|-------------------:|----------------:|
| 1    | 01/01/2023 | 5,28        | 5,5            | 15592          | 78,54              | 922780          |
| 2    | 02/01/2023 | 5,28        | 5,5            | 15572          | 78,54              | 931360          |
| 3    | 03/01/2023 | 5,28        | 5,5            | 15590          | 78,54              | 932370          |
| 4    | 04/01/2023 | 5,28        | 5,5            | 15615          | 78,54              | 936400          |
| ...  | ...        | ...         | ...            | ...            | ...                | ...             |
| 1001 | 27/09/2025 | 2,65        | 4,75           | 16775          | 66,81              | 2100000         |
| 1002 | 28/09/2025 | 2,65        | 4,75           | 16775          | 66,81              | 2100000         |
| 1003 | 29/09/2025 | 2,65        | 4,75           | 16680          | 66,81              | 2137000         |
| 1004 | 30/09/2025 | 2,65        | 4,75           | 16692          | 66,81              | 2146000         |

*Source: [Sharia Coin](https://shariacoin.co.id) | [Bank Indonesia](https://www.bi.go.id) | [Ditjen Migas ESDM](https://migas.esdm.go.id)*

## Method
***Long Short-Term Memory (LSTM)*** is a type of ***Recurrent Neural Network (RNN)*** architecture designed to process sequential data, such as time series, while retaining relevant information over long periods. It uses a memory cell controlled by gates (forget, input, and output) that regulate what information is kept, added, or passed on, which helps reduce the vanishing gradient problem found in standard *RNN*s. 

*LSTM* addresses this with a memory cell regulated by three gates:
- **Forget gate**: decides which past information to discard.
- **Input gate**: decides which new information to store in the cell.
- **Output gate**: decides which part of the memory is passed on as output.

*Source: [Wikipedia](https://en.wikipedia.org/wiki/Long_short-term_memory)*

## Result
<table>
<tr>
<td valign="top" width="30%">

| Parameter      | Nilai |
|:---------------|------:|
| Unit           | 100   |
| *Epoch*        | 100   |
| *Batch size*   | 64    |

</td>
<td width="5%"></td>
<td valign="top" width="65%">

| Data       | MAE        | MAPE (%) |
|:-----------|-----------:|---------:|
| *Training* | 7944,0218  | 0,7162   |
| *Testing*  | 15205,8567 | 0,8768   |

</td>
</tr>
</table>

## Tools
<p align="left">
  <a href="https://www.python.org"><img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"></a>
  <a href="https://numpy.org"><img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white" alt="NumPy"></a>
  <a href="https://pandas.pydata.org"><img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="Pandas"></a>
  <a href="https://www.tensorflow.org"><img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white" alt="TensorFlow"></a>
  <a href="https://keras.io"><img src="https://img.shields.io/badge/Keras-D00000?style=for-the-badge&logo=keras&logoColor=white" alt="Keras"></a>
  <a href="https://scikit-learn.org"><img src="https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white" alt="scikit-learn"></a>
  <a href="https://flask.palletsprojects.com"><img src="https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white" alt="Flask"></a>
  <a href="https://jupyter.org"><img src="https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white" alt="Jupyter Notebook"></a>
  <a href="https://www.docker.com"><img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker"></a>
</p>

## Installation
##### 1. Clone Repository
```bash
git clone https://github.com/fadlaniman/gold-predict-system.git
```
##### 2. Build Docker Image
```bash
docker build -t gold-predict-system .
```
##### 3. Running Application
```bash
docker run -p 5000:5000 --name gold-predict-container gold-predict-system
```
##### 4. Access the Application
```bash
Open your browser and go to `http://localhost:5000`.
```
