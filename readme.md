# Automated Qwirkle Connect Scoring using Computer Vision
This project implements an automated scoring system for Qwirkle Connect, developed for a Computer Vision course assignment.

Given a sequence of board images (initial configuration + 20 moves), the system automatically:
 - Detects newly placed tiles
 - Identifies their position
 - Classifies their shape
 - Determines their color
 - Computes the score for each move

The pipeline consists of:
- Board extraction using HSV masking and contour detection
- Change detection by comparing board cells between consecutive images
- Shape recognition via template matching with margin-aware templates
- Color detection using HSV masks
- Score computation based on Qwirkle rules (line scoring, bonuses, Qwirkle bonus)

The system is fully automatic and generates _.txt_ output files matching the official evaluation format.
## Config

This project has been compiled using a virtual environment based on **Python 3.13.2**.

To compile this project, please make sure you've installed the following **libraries**:
```
ipykernel==7.1.0
ipython==9.7.0
jupyter_client==8.6.3
jupyter_core==5.9.1
matplotlib==3.10.7
matplotlib-inline==0.2.1
numpy==2.2.6
opencv-python==4.12.0.88
scikit-image==0.25.2
```

## Running the source code
To run the code, please compile each cell from main.ipynb

The function that computes the predictions is *solve(no_games, source_directory = 'test')*.
The first parameter is the number of games from the test directory. For each board state i_j.jpg, the function creates the file i_j.txt in the directory predictions_351_Asavei_Roxana and outputs the corresponding result.
