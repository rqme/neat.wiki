```sh
./xor --config-path "." --archive-path "/tmp" --archive-name "xor" --web-path "/tmp" --check-stop -best
Run   Iters.   Seconds    Nodes     Conns    Fitness   Fail   Comment 
--- --------- --------- --------- --------- --------- ------ ---------
  0        25     1.234        10        18    12.793        
  1        22     0.983         6         9    13.498        
  2        75     6.225        11        27    15.995        
  3        32     1.890         8        15    15.998        
  4        27     1.425         6        10    12.738        
  5        44     2.788         8        15    16.000        
  6        16     0.676         5         7    12.776        
  7        60     4.793        14        34    15.162        
  8        25     1.328         8        14    12.970        
  9        98    12.014        29        68    15.988        

Summary for trials excluding failures (and time for skipped)
      Iters.   Seconds    Nodes     Conns    Fitness
--- --------- --------- --------- --------- ---------
MIN        16     0.676         5         7    12.738        
AVG        42     3.336        10        22    14.392        
MAX        98    12.014        29        68    16.000        

Evaluation of best genome for trial 0
XOR Evaluation for genome 3934
------------------------------------------
For {0,0}, expected 0. output was 0.000108
For {0,1}, expected 1. output was 0.999432
For {1,0}, expected 1. output was 1.000000
For {1,1}, expected 0. output was 0.422576

Evaluation of best genome for trial 1
XOR Evaluation for genome 3435
------------------------------------------
For {0,0}, expected 0. output was 0.000000
For {0,1}, expected 1. output was 1.000000
For {1,0}, expected 1. output was 0.690634
For {1,1}, expected 0. output was 0.016699

Evaluation of best genome for trial 2
XOR Evaluation for genome 11550
------------------------------------------
For {0,0}, expected 0. output was 0.000000
For {0,1}, expected 1. output was 0.999320
For {1,0}, expected 1. output was 1.000000
For {1,1}, expected 0. output was 0.000000

Evaluation of best genome for trial 3
XOR Evaluation for genome 4992
------------------------------------------
For {0,0}, expected 0. output was 0.000000
For {0,1}, expected 1. output was 0.999998
For {1,0}, expected 1. output was 1.000000
For {1,1}, expected 0. output was 0.000205

Evaluation of best genome for trial 4
XOR Evaluation for genome 4218
------------------------------------------
For {0,0}, expected 0. output was 0.000000
For {0,1}, expected 1. output was 0.569199
For {1,0}, expected 1. output was 0.999848
For {1,1}, expected 0. output was 0.000000

Evaluation of best genome for trial 5
XOR Evaluation for genome 6882
------------------------------------------
For {0,0}, expected 0. output was 0.000000
For {0,1}, expected 1. output was 1.000000
For {1,0}, expected 1. output was 0.999994
For {1,1}, expected 0. output was 0.000000

Evaluation of best genome for trial 6
XOR Evaluation for genome 2549
------------------------------------------
For {0,0}, expected 0. output was 0.000000
For {0,1}, expected 1. output was 0.977564
For {1,0}, expected 1. output was 1.000000
For {1,1}, expected 0. output was 0.403270

Evaluation of best genome for trial 7
XOR Evaluation for genome 9250
------------------------------------------
For {0,0}, expected 0. output was 0.000000
For {0,1}, expected 1. output was 1.000000
For {1,0}, expected 1. output was 0.893853
For {1,1}, expected 0. output was 0.000000

Evaluation of best genome for trial 8
XOR Evaluation for genome 3912
------------------------------------------
For {0,0}, expected 0. output was 0.000000
For {0,1}, expected 1. output was 1.000000
For {1,0}, expected 1. output was 0.601435
For {1,1}, expected 0. output was 0.000025

Evaluation of best genome for trial 9
XOR Evaluation for genome 15157
------------------------------------------
For {0,0}, expected 0. output was 0.001479
For {0,1}, expected 1. output was 1.000000
For {1,0}, expected 1. output was 1.000000
For {1,1}, expected 0. output was 0.000046
```