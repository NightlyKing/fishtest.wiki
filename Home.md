## Measuring changes in speed (nodes/second)

To measure the change of speed for different versions of Stockfish, use one of these applications/scripts:

Cross platform:
* [pyshbench](https://github.com/hazzl/pyshbench): download the latest release [pyshbench](https://github.com/hazzl/pyshbench/archive/master.zip)

Windows specific:
* [FishBench](https://github.com/zardav/FishBench): download the latest release [Fishbench v6.0](https://github.com/zardav/FishBench/releases/download/v6.0/FishBench.zip)
* [Buildtester](http://software.farseer.org/): download the latest release [Buildtester 1.4.7.0](http://software.farseer.org/Software/BuildTester.7z)

Note:
* Don't run other applications like the fishtest worker when measuring the speed of Stockfish
* Run at least 20 benchmarks for each build of Stockfish to obtain accurate results
* A speedup of 0.3% could be meaningless (i.e. within the measurement noise)

### Testing for speed differences under "fishtest like" conditions

In order to get a better estimate on how big the speed difference is under common fishtest conditions (i.e. concurrent instances of Stockfish) one can use the bash script `bench_parallel.sh` below:

<details><summary>click to view</summary>

```bash
#!/bin/bash
_bench () {
${1} << EOF > /dev/null 2>> ${2}
bench 16 1 ${depth} default depth
EOF
}
# _bench function customization example
# setoption name SyzygyPath value C:\table_bases\wdl345;C:\table_bases\dtz345
# bench 128 4 ${depth} default depth

if [[ ${#} -ne 4 ]]; then
cat << EOF
usage: ${0} sf_base sf_test depth n_runs
fast sf_test:
${0} ./stockfish_base ./stockfish_test 13 10
slow sf_test:
${0} ./stockfish_base ./stockfish_test 20 10
EOF
exit 1
fi

sf_base=${1}
sf_test=${2}
depth=${3}
n_runs=${4}

# preload of CPU/cache/memory
(_bench ${sf_base} sf_base0.txt)&
(_bench ${sf_test} sf_test0.txt)& 
wait

# temporary files initialization
: > sf_base0.txt
: > sf_test0.txt
: > sf_temp0.txt

# bench loop: SMP bench with background subshells
for ((k=1; k<=${n_runs}; k++)); do
    printf "run %3d /%3d\n" ${k} ${n_runs}

    # swap the execution order to avoid bias
    if [ $((k%2)) -eq 0 ]; then
        (_bench ${sf_base} sf_base0.txt)&
        (_bench ${sf_test} sf_test0.txt)&
        wait
    else
        (_bench ${sf_test} sf_test0.txt)&
        (_bench ${sf_base} sf_base0.txt)&
        wait
    fi
  done

# text processing to extract nps values
cat sf_base0.txt | grep second | grep -Eo '[0-9]{1,}' > sf_base1.txt
cat sf_test0.txt | grep second | grep -Eo '[0-9]{1,}' > sf_test1.txt

for ((k=1; k<=${n_runs}; k++)); do
    echo ${k} >> sf_temp0.txt
done

printf "\nrun\tsf_base\tsf_test\tdiff\n"
paste sf_temp0.txt sf_base1.txt sf_test1.txt | awk '{printf "%3d  %d  %d  %+d\n", $1, $2, $3, $3-$2}'
paste sf_base1.txt sf_test1.txt | awk '{printf "%d\t%d\t%d\n", $1, $2, $2-$1}' > sf_temp0.txt

# compute: sample mean, 1.96 * std of sample mean (95% of samples), speedup
# std of sample mean = sqrt(NR/(NR-1)) * (std population) / sqrt(NR)
cat sf_temp0.txt | awk '{sum1 += $1 ; sumq1 += $1**2 ;sum2 += $2 ; sumq2 += $2**2 ;sum3 += $3 ; sumq3 += $3**2 } END {printf "\nsf_base = %10d +/- %d\nsf_test = %10d +/- %d\ndiff   = %10d +/- %d\nspeedup = %.6f\n\n", sum1/NR , 1.96 * sqrt(sumq1/NR - (sum1/NR)**2)/sqrt(NR-1) , sum2/NR , 1.96 * sqrt(sumq2/NR - (sum2/NR)**2)/sqrt(NR-1) , sum3/NR  , 1.96 * sqrt(sumq3/NR - (sum3/NR)**2)/sqrt(NR-1) , (sum2 - sum1)/sum1 }'

# remove temporary files
rm -f sf_base0.txt sf_test0.txt sf_temp0.txt sf_base1.txt sf_test1.txt
```
</details>