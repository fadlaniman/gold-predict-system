## Preview
<p align="center">
  <img src="https://github.com/user-attachments/assets/a1a72b73-563b-48bc-ac11-e9cf57579f51" alt="Arsitektur sistem" width="700">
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

## Installation
#### 1. Build Docker Image
```bash
docker build -t gold-predict-system .
```
#### 2. Running Application
```bash
docker run -p 5000:5000 --name gold-predict-container gold-predict-system
```
