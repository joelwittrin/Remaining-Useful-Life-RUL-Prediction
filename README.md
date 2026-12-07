# Remaining Useful Life prediction with LSTMs

This project predicts how many cycles an aircraft engine has left before it fails, based on its sensor readings. It uses an LSTM network trained on NASA's C-MAPSS dataset (subset FD001) and started as an exercise in a deep learning course at Uppsala University.

The model takes the last 30 cycles of 14 sensors as input. During training the remaining life is capped at 125 cycles, since a healthy engine shows no signs of how long it will last. On the test set the model is off by about 12 cycles on average (RMSE about 16 cycles). The notebook also uses the prediction errors to estimate when maintenance should be recommended.

To run it, open `rul_lstm_cmapss.ipynb` in Jupyter or Google Colab and run all cells. The data is downloaded automatically.

Data: A. Saxena, K. Goebel, D. Simon and N. Eklund, "Damage Propagation Modeling for Aircraft Engine Run-to-Failure Simulation", PHM 2008.
