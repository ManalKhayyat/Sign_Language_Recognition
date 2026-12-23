# Smart_Glove_ASL_Recognition

## Overview

This repository contains the sign recognition code for the research paper **“Sensor-Based Smart Glove with Deep Learning Hybrid Model for Sign Language Recognition and Bilingual Text and Speech Generation”**.

The three notebooks use glove sensor readings to recognize isolated American Sign Language (ASL) signs.

## Repository Contents

| Notebook | Description |
| --- | --- |
| [1DCNN.ipynb](1DCNN.ipynb) | Uses a one-dimensional convolutional neural network to detect short movement patterns. |
| [GRU.ipynb](GRU.ipynb) | Uses bidirectional gated recurrent units to track how hand movements change over time. |
| [CNN_GRU.ipynb](CNN_GRU.ipynb) | Combines convolutional features with a GRU to recognize signs from movement patterns and their timing. |

## Dataset

The experiments use the [Sensor-Based American Sign Language Recognition dataset](https://www.kaggle.com/datasets/mouadfiali/sensor-based-american-sign-language-recognition/data) on Kaggle.
