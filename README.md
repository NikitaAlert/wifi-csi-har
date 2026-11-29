# WiFi-Based Human Activity Recognition: Robustness of CNN Architectures

Course project (Neural Networks and Deep Learning, University of Padua, Erasmus).

**Report:** [`report.pdf`](NN_DL_Project_Submission_Nikita_Alert.pdf)

## Overview
Human activity recognition from WiFi Channel State Information (CSI), represented as
Doppler spectrograms. The project reproduces the CNN baseline of the SHARP framework
(Meneghello et al., 2023) and tests whether alternative lightweight CNNs with a similar
parameter budget (~150k parameters) can replace it. All models were trained in PyTorch
on scenario S1a and tested on unseen rooms, recording sessions and users.

## Key results
| Model | S1a (seen) | S1b (unseen room) | S2a (unseen session) | S3a (unseen session + user) |
|---|---|---|---|---|
| SHARP baseline CNN | 62.4 % | 48.0 % | 23.0 % | 40.0 % |
| Residual CNN | 86.8 % | 35.5 % | 14.3 % | 28.6 % |

- The Residual CNN is best on the training scenario but generalizes worse than the baseline.
- Gaussian noise, symmetric frequency masking and time reversal gave no consistent improvement.
- The compact sequential CNN had not fully converged and is not part of the generalization study.

## Limitations
- Training was restricted to S1a due to Colab memory limits; only scenarios S1-S3 and rooms a/b were used.
- S2a and S3a lack some activity classes; predictions of missing classes count as errors.
- Few architectures and hyperparameters were explored.

## Data
The pre-extracted Doppler spectrogram dataset was provided by the course supervisor and
is not included here. It originates from the SHARP project.

## Reference
F. Meneghello et al., "SHARP: Environment and person independent activity recognition with
commodity IEEE 802.11 access points," IEEE Transactions on Mobile Computing, 22(10), 2023.

## Author
Nikita Michael Alert
