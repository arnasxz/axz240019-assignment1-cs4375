# axz240019-assignment1-cs4375
Assignment1 Code Repo for Arnas Zagorskas (axz240019)

## Run Results

### FFNN HD64
```
python ./ffnn.py --hidden_dim 64  --epochs 5 --train_data training.json --val_data validation.json
========== Loading data ==========
========== Vectorizing data ==========
========== Training for 5 epochs ==========
Training started for epoch 1
100%|██████████████████████████████████████████████████████████████████████████████| 1000/1000 [01:07<00:00, 14.73it/s]
Training completed for epoch 1
Training accuracy for epoch 1: 0.4168125
Training time for this epoch: 67.87461614608765
Validation started for epoch 1
100%|█████████████████████████████████████████████████████████████████████████████████| 50/50 [00:00<00:00, 227.90it/s]
Validation completed for epoch 1
Validation accuracy for epoch 1: 0.49
Validation time for this epoch: 0.2204585075378418
Training started for epoch 2
100%|██████████████████████████████████████████████████████████████████████████████| 1000/1000 [01:17<00:00, 12.95it/s]
Training completed for epoch 2
Training accuracy for epoch 2: 0.51025
Training time for this epoch: 77.21625757217407
Validation started for epoch 2
100%|█████████████████████████████████████████████████████████████████████████████████| 50/50 [00:00<00:00, 240.79it/s]
Validation completed for epoch 2
Validation accuracy for epoch 2: 0.50125
Validation time for this epoch: 0.20824980735778809
Training started for epoch 3
100%|██████████████████████████████████████████████████████████████████████████████| 1000/1000 [01:20<00:00, 12.47it/s]
Training completed for epoch 3
Training accuracy for epoch 3: 0.541375
Training time for this epoch: 80.18397736549377
Validation started for epoch 3
100%|█████████████████████████████████████████████████████████████████████████████████| 50/50 [00:00<00:00, 229.57it/s]
Validation completed for epoch 3
Validation accuracy for epoch 3: 0.56125
Validation time for this epoch: 0.2185227870941162
Training started for epoch 4
100%|██████████████████████████████████████████████████████████████████████████████| 1000/1000 [01:22<00:00, 12.16it/s]
Training completed for epoch 4
Training accuracy for epoch 4: 0.5875625
Training time for this epoch: 82.23075342178345
Validation started for epoch 4
100%|█████████████████████████████████████████████████████████████████████████████████| 50/50 [00:00<00:00, 251.37it/s]
Validation completed for epoch 4
Validation accuracy for epoch 4: 0.49375
Validation time for this epoch: 0.1995222568511963
Training started for epoch 5
100%|██████████████████████████████████████████████████████████████████████████████| 1000/1000 [01:25<00:00, 11.71it/s]
Training completed for epoch 5
Training accuracy for epoch 5: 0.60625
Training time for this epoch: 85.39587497711182
Validation started for epoch 5
100%|█████████████████████████████████████████████████████████████████████████████████| 50/50 [00:00<00:00, 250.90it/s]
Validation completed for epoch 5
Validation accuracy for epoch 5: 0.5
Validation time for this epoch: 0.19999337196350098
```

### FFNN Run HD128
```
python ./ffnn.py --hidden_dim 128  --epochs 5 --train_data training.json --val_data validation.json
========== Loading data ==========
========== Vectorizing data ==========
========== Training for 5 epochs ==========
Training started for epoch 1
100%|██████████████████████████████████████████████████████████████████████████████| 1000/1000 [02:11<00:00,  7.58it/s]
Training completed for epoch 1
Training accuracy for epoch 1: 0.4186875
Training time for this epoch: 131.98003244400024
Validation started for epoch 1
100%|██████████████████████████████████████████████████████████████████████████████████| 50/50 [00:00<00:00, 62.59it/s]
Validation completed for epoch 1
Validation accuracy for epoch 1: 0.5425
Validation time for this epoch: 0.7996006011962891
Training started for epoch 2
100%|██████████████████████████████████████████████████████████████████████████████| 1000/1000 [02:32<00:00,  6.54it/s]
Training completed for epoch 2
Training accuracy for epoch 2: 0.5050625
Training time for this epoch: 152.86168003082275
Validation started for epoch 2
100%|██████████████████████████████████████████████████████████████████████████████████| 50/50 [00:00<00:00, 64.53it/s]
Validation completed for epoch 2
Validation accuracy for epoch 2: 0.50375
Validation time for this epoch: 0.7757058143615723
Training started for epoch 3
100%|██████████████████████████████████████████████████████████████████████████████| 1000/1000 [02:41<00:00,  6.21it/s]
Training completed for epoch 3
Training accuracy for epoch 3: 0.54475
Training time for this epoch: 161.12633514404297
Validation started for epoch 3
100%|██████████████████████████████████████████████████████████████████████████████████| 50/50 [00:00<00:00, 63.64it/s]
Validation completed for epoch 3
Validation accuracy for epoch 3: 0.55125
Validation time for this epoch: 0.7866239547729492
Training started for epoch 4
100%|██████████████████████████████████████████████████████████████████████████████| 1000/1000 [02:44<00:00,  6.08it/s]
Training completed for epoch 4
Training accuracy for epoch 4: 0.586875
Training time for this epoch: 164.48944282531738
Validation started for epoch 4
100%|██████████████████████████████████████████████████████████████████████████████████| 50/50 [00:00<00:00, 63.47it/s]
Validation completed for epoch 4
Validation accuracy for epoch 4: 0.51125
Validation time for this epoch: 0.788374662399292
Training started for epoch 5
100%|██████████████████████████████████████████████████████████████████████████████| 1000/1000 [02:56<00:00,  5.68it/s]
Training completed for epoch 5
Training accuracy for epoch 5: 0.611875
Training time for this epoch: 176.19625878334045
Validation started for epoch 5
100%|██████████████████████████████████████████████████████████████████████████████████| 50/50 [00:00<00:00, 62.85it/s]
Validation completed for epoch 5
Validation accuracy for epoch 5: 0.46
Validation time for this epoch: 0.796370267868042
```

### FFNN Run HD256
```
python ./ffnn.py --hidden_dim 256 --epochs 5 --train_data training.json --val_data validation.json
========== Loading data ==========
========== Vectorizing data ==========
========== Training for 5 epochs ==========
Training started for epoch 1
100%|██████████████████████████████████████████████████████████████████████████████| 1000/1000 [04:25<00:00,  3.77it/s]
Training completed for epoch 1
Training accuracy for epoch 1: 0.425625
Training time for this epoch: 265.10118985176086
Validation started for epoch 1
100%|██████████████████████████████████████████████████████████████████████████████████| 50/50 [00:01<00:00, 25.09it/s]
Validation completed for epoch 1
Validation accuracy for epoch 1: 0.52875
Validation time for this epoch: 1.993398666381836
Training started for epoch 2
100%|██████████████████████████████████████████████████████████████████████████████| 1000/1000 [05:14<00:00,  3.18it/s]
Training completed for epoch 2
Training accuracy for epoch 2: 0.5095625
Training time for this epoch: 314.58997082710266
Validation started for epoch 2
100%|██████████████████████████████████████████████████████████████████████████████████| 50/50 [00:02<00:00, 24.78it/s]
Validation completed for epoch 2
Validation accuracy for epoch 2: 0.445
Validation time for this epoch: 2.018416166305542
Training started for epoch 3
100%|██████████████████████████████████████████████████████████████████████████████| 1000/1000 [05:25<00:00,  3.07it/s]
Training completed for epoch 3
Training accuracy for epoch 3: 0.5441875
Training time for this epoch: 325.9897518157959
Validation started for epoch 3
100%|██████████████████████████████████████████████████████████████████████████████████| 50/50 [00:02<00:00, 24.96it/s]
Validation completed for epoch 3
Validation accuracy for epoch 3: 0.56375
Validation time for this epoch: 2.0037360191345215
Training started for epoch 4
100%|██████████████████████████████████████████████████████████████████████████████| 1000/1000 [05:30<00:00,  3.03it/s]
Training completed for epoch 4
Training accuracy for epoch 4: 0.5849375
Training time for this epoch: 330.30925035476685
Validation started for epoch 4
100%|██████████████████████████████████████████████████████████████████████████████████| 50/50 [00:01<00:00, 25.29it/s]
Validation completed for epoch 4
Validation accuracy for epoch 4: 0.5275
Validation time for this epoch: 1.9779374599456787
Training started for epoch 5
100%|██████████████████████████████████████████████████████████████████████████████| 1000/1000 [05:35<00:00,  2.98it/s]
Training completed for epoch 5
Training accuracy for epoch 5: 0.62225
Training time for this epoch: 335.8038365840912
Validation started for epoch 5
100%|██████████████████████████████████████████████████████████████████████████████████| 50/50 [00:01<00:00, 25.11it/s]
Validation completed for epoch 5
Validation accuracy for epoch 5: 0.51625
Validation time for this epoch: 1.9919555187225342
```
---

### RNN Run HD64
```
python .\rnn.py -hd 64 -e 5 --train_data training.json --val_data validation.json
========== Loading data ==========
========== Vectorizing data ==========
Training started for epoch 1
100%|██████████████████████████████████████████████████████████████████████████████| 1000/1000 [01:18<00:00, 12.79it/s]
tensor(25.2167)
Training completed for epoch 1
Training accuracy for epoch 1: 0.259375
Validation started for epoch 1
100%|███████████████████████████████████████████████████████████████████████████████| 800/800 [00:01<00:00, 629.16it/s]
Validation completed for epoch 1
Validation accuracy for epoch 1: 0.24625
Training started for epoch 2
100%|██████████████████████████████████████████████████████████████████████████████| 1000/1000 [01:15<00:00, 13.17it/s]
tensor(16.5420)
Training completed for epoch 2
Training accuracy for epoch 2: 0.268125
Validation started for epoch 2
100%|███████████████████████████████████████████████████████████████████████████████| 800/800 [00:01<00:00, 608.88it/s]
Validation completed for epoch 2
Validation accuracy for epoch 2: 0.42375
Training started for epoch 3
100%|██████████████████████████████████████████████████████████████████████████████| 1000/1000 [01:16<00:00, 13.05it/s]
tensor(24.7402)
Training completed for epoch 3
Training accuracy for epoch 3: 0.2599375
Validation started for epoch 3
100%|███████████████████████████████████████████████████████████████████████████████| 800/800 [00:01<00:00, 651.01it/s]
Validation completed for epoch 3
Validation accuracy for epoch 3: 0.52125
Training started for epoch 4
100%|██████████████████████████████████████████████████████████████████████████████| 1000/1000 [01:14<00:00, 13.41it/s]
tensor(8.3457)
Training completed for epoch 4
Training accuracy for epoch 4: 0.31
Validation started for epoch 4
100%|███████████████████████████████████████████████████████████████████████████████| 800/800 [00:01<00:00, 627.29it/s]
Validation completed for epoch 4
Validation accuracy for epoch 4: 0.27625
Training done to avoid overfitting!
Best validation accuracy is: 0.52125
```

### RNN Run HD128
```
python .\rnn.py -hd 128 -e 5 --train_data training.json --val_data validation.json
========== Loading data ==========
========== Vectorizing data ==========
Training started for epoch 1
100%|██████████████████████████████████████████████████████████████████████████████| 1000/1000 [01:44<00:00,  9.58it/s]
tensor(2.1625)
Training completed for epoch 1
Training accuracy for epoch 1: 0.326125
Validation started for epoch 1
100%|███████████████████████████████████████████████████████████████████████████████| 800/800 [00:01<00:00, 543.91it/s]
Validation completed for epoch 1
Validation accuracy for epoch 1: 0.3875
Training started for epoch 2
100%|██████████████████████████████████████████████████████████████████████████████| 1000/1000 [01:34<00:00, 10.53it/s]
tensor(1.6616)
Training completed for epoch 2
Training accuracy for epoch 2: 0.3285625
Validation started for epoch 2
100%|███████████████████████████████████████████████████████████████████████████████| 800/800 [00:01<00:00, 578.69it/s]
Validation completed for epoch 2
Validation accuracy for epoch 2: 0.31
Training done to avoid overfitting!
Best validation accuracy is: 0.3875
```

### RNN Run HD256
```
python .\rnn.py -hd 256 -e 5 --train_data training.json --val_data validation.json
========== Loading data ==========
========== Vectorizing data ==========
Training started for epoch 1
100%|██████████████████████████████████████████████████████████████████████████████| 1000/1000 [03:16<00:00,  5.09it/s]
tensor(2.4068)
Training completed for epoch 1
Training accuracy for epoch 1: 0.267375
Validation started for epoch 1
100%|███████████████████████████████████████████████████████████████████████████████| 800/800 [00:01<00:00, 476.05it/s]
Validation completed for epoch 1
Validation accuracy for epoch 1: 0.22125
Training started for epoch 2
100%|██████████████████████████████████████████████████████████████████████████████| 1000/1000 [02:09<00:00,  7.71it/s]
tensor(1.8830)
Training completed for epoch 2
Training accuracy for epoch 2: 0.253125
Validation started for epoch 2
100%|███████████████████████████████████████████████████████████████████████████████| 800/800 [00:01<00:00, 453.69it/s]
Validation completed for epoch 2
Validation accuracy for epoch 2: 0.1675
Training started for epoch 3
100%|██████████████████████████████████████████████████████████████████████████████| 1000/1000 [02:10<00:00,  7.66it/s]
tensor(1.8959)
Training completed for epoch 3
Training accuracy for epoch 3: 0.261125
Validation started for epoch 3
100%|███████████████████████████████████████████████████████████████████████████████| 800/800 [00:01<00:00, 475.43it/s]
Validation completed for epoch 3
Validation accuracy for epoch 3: 0.2275
Training started for epoch 4
100%|██████████████████████████████████████████████████████████████████████████████| 1000/1000 [02:11<00:00,  7.61it/s]
tensor(2.0274)
Training completed for epoch 4
Training accuracy for epoch 4: 0.2590625
Validation started for epoch 4
100%|███████████████████████████████████████████████████████████████████████████████| 800/800 [00:01<00:00, 487.11it/s]
Validation completed for epoch 4
Validation accuracy for epoch 4: 0.30125
Training started for epoch 5
100%|██████████████████████████████████████████████████████████████████████████████| 1000/1000 [02:09<00:00,  7.73it/s]
tensor(2.0479)
Training completed for epoch 5
Training accuracy for epoch 5: 0.253375
Validation started for epoch 5
100%|███████████████████████████████████████████████████████████████████████████████| 800/800 [00:01<00:00, 455.20it/s]
Validation completed for epoch 5
Validation accuracy for epoch 5: 0.295
Training done to avoid overfitting!
Best validation accuracy is: 0.30125
```