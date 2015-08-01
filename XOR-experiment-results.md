```sh
./xor --config-path "." --archive-path "/tmp" --archive-name "xor" --web-path "/tmp" --check-stop --best
Run   Iters.   Seconds    Nodes     Conns    Fitness   Fail   Comment 
--- --------- --------- --------- --------- --------- ------ ---------
  0     0.510        16         6        10    13.441        
  1     0.373        14         6         9    11.841        
  2     1.299        40         7        11    13.554        
  3     0.655        23         6         9    12.342        
  4     2.966        67        12        29    12.924        
  5     0.274        10         6         9    11.606        
  6     1.426        41        10        16    13.750        
  7     0.206         8         6         8    10.202        
  8     5.597       100                                Yes   No solution found
  9     1.465        42         7        13    15.401        

Summary for trials excluding failures (and time for skipped)
MIN     0.206         8         6         8    10.202        
AVG     1.019        29         7        13    12.784        
MAX     2.966        67        12        29    15.401        

Evaluation of best genome for trial 0
XOR Evaluation for genome 2448
------------------------------------------
For {0,0}, expected 0. output was 0.000218
For {0,1}, expected 1. output was 0.992945
For {1,0}, expected 1. output was 0.996862
For {1,1}, expected 0. output was 0.323426

Evaluation of best genome for trial 1
XOR Evaluation for genome 2174
------------------------------------------
For {0,0}, expected 0. output was 0.001358
For {0,1}, expected 1. output was 0.764563
For {1,0}, expected 1. output was 0.682394
For {1,1}, expected 0. output was 0.004483

Evaluation of best genome for trial 2
XOR Evaluation for genome 6227
------------------------------------------
For {0,0}, expected 0. output was 0.000000
For {0,1}, expected 1. output was 0.999856
For {1,0}, expected 1. output was 0.756654
For {1,1}, expected 0. output was 0.074938

Evaluation of best genome for trial 3
XOR Evaluation for genome 3536
------------------------------------------
For {0,0}, expected 0. output was 0.027085
For {0,1}, expected 1. output was 0.979287
For {1,0}, expected 1. output was 0.964338
For {1,1}, expected 0. output was 0.403459

Evaluation of best genome for trial 4
XOR Evaluation for genome 10305
------------------------------------------
For {0,0}, expected 0. output was 0.387231
For {0,1}, expected 1. output was 0.983020
For {1,0}, expected 1. output was 0.999168
For {1,1}, expected 0. output was 0.000000

Evaluation of best genome for trial 5
XOR Evaluation for genome 1533
------------------------------------------
For {0,0}, expected 0. output was 0.132935
For {0,1}, expected 1. output was 0.820976
For {1,0}, expected 1. output was 0.843215
For {1,1}, expected 0. output was 0.124458

Evaluation of best genome for trial 6
XOR Evaluation for genome 6307
------------------------------------------
For {0,0}, expected 0. output was 0.000008
For {0,1}, expected 1. output was 0.962656
For {1,0}, expected 1. output was 0.995225
For {1,1}, expected 0. output was 0.249722

Evaluation of best genome for trial 7
XOR Evaluation for genome 1317
------------------------------------------
For {0,0}, expected 0. output was 0.269005
For {0,1}, expected 1. output was 0.963002
For {1,0}, expected 1. output was 0.980832
For {1,1}, expected 0. output was 0.480814

Evaluation of best genome for trial 9
XOR Evaluation for genome 6535
------------------------------------------
For {0,0}, expected 0. output was 0.000000
For {0,1}, expected 1. output was 0.925483
For {1,0}, expected 1. output was 0.999461
For {1,1}, expected 0. output was 0.000581
```