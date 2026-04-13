# Coding Journal - Parts 1 to 9 (2026-04-13)

## Original Learning Path Prompt
Source: `bash_fundamentals_to_tree.sh`

- Part 1: basic output
- Part 2: variables
- Part 3: one loop (line repetition)
- Part 4: one loop (same-line repetition)
- Part 5: nested loops with distinct variable names
- Part 6: left triangle
- Part 7: right-aligned staircase with spaces
- Part 8: centered pyramid
- Part 9: stacked triangles + trunk + pot (Christmas tree)

## My Process (Part 1 -> Part 9)

### Part 1 - Output
My attempt notes:
```bash
# echo "hello"
# printf "###\n"
```

### Part 2 - Variables
My attempt notes:
```bash
# A=3
# echo "the value is $A"
#
# NAME=bash
# printf "hello, $NAME\n"
```

### Part 3 - One loop (repeat line)
My attempt notes:
```bash
# v=4
# for ((i=1; i<=v; i++)); do
#     echo "row"
# done
#
# read -r R
# for ((i=1; i<=R; i++)); do
#     printf "row\n"
# done
```

### Part 4 - Same-line repetition
My attempt notes:
```bash
# R=5
# for ((i=1; i<=R; i++)); do
#     printf "#"
# done
# printf "\n"
#
# read -r R
# for ((i=1; i<=R; i++)); do
#     printf "#"
# done
# printf "\n"
```

### Part 5 - Nested loops (two variable names)
My attempt notes:
```bash
# for ((Line=1; Line<=3; Line++)); do
#     for ((col=1; col<=4; col++)); do
#         printf '*'
#     done
#     printf '\n'
# done
#
# read -r R
# for ((ROWS=1; ROWS<=R; ROWS++)); do
#     for ((COLS=1; COLS<=R; COLS++)); do
#         printf '*'
#     done
#     printf '\n'
# done
```

### Part 6 - Left triangle
My attempt notes:
```bash
# read -r N
# for ((y=1; y<=N; y++)); do
#     for ((x=1;x<=y; x++)); do
#         printf '#'
#     done
#     printf '\n'
# done
```

### Part 7 - Right-aligned staircase
My attempt notes:
```bash
# read -r N
# for ((i=1; i<=N; i++)); do
#     for ((x=1; x<=N-i; x++)); do
#         printf ' '
#     done
#     for ((y=1; y<=i; y++)); do
#         printf '#'
#     done
#     printf '\n'
# done
```

### Part 8 - Centered pyramid
My attempt notes (active block still in file bottom):
```bash
read -r R
for ((y=1; y<=R; y++)); do
    for ((S=1; S<=R-y; S++)); do
        printf ' '
    done
    for ((H=1; H<=2*y-1; H++)); do
        printf '#'
    done
    printf '\n'
done
```

### Part 9 - Christmas tree (my current code)
```bash
read -r A
read -r B

for ((y=1; y<=A; y++)); do
    for ((a=1; a<=B-y; a++)); do
        printf ' '
    done
    for ((h=1; h<=2*y-1; h++)); do
        printf '*'
    done
    printf '\n'
done

for ((x=B-A; x<=B; x++)); do
    for ((b=1; b<=B-x; b++)); do
        printf ' '
    done
    for ((H=1; H<=2*x-1; H++)); do
        printf '#'
    done
    printf '\n'
done

# trunk
for ((y=1; y<=2; y++)); do
    for ((a=1; a<=B-2; a++)); do
        printf ' '
    done
    printf '000'
    printf '\n'
done

# pot
for ((y=1; y<=3; y++)); do
    for ((a=1; a<=B-4; a++)); do
        printf ' '
    done
    printf 'OOOOOOO'
    printf '\n'
done
```

## My Takeaways
- I can now form row-based formulas (spaces + symbols) for shape problems.
- I understand when loop variable names must be different (nested loops) vs reused (separate loops).
- I used `*` and `#` intentionally to visualize section boundaries in Part 9.
