# Homework
#!/bin/bash

# Script "etwoa" - prints the sum of two integers
# Usage: ./etwoa 3 5
etwoa() {
    if [ $# -ne 2 ]; then
        echo "Usage: etwoa <integer1> <integer2>"
        return 1
    fi
    
    local a=$1
    local b=$2
    local sum=$((a + b))
    echo "The sum of $a and $b is: $sum"
}

# Script "etwob" - prints the division of two integers
# Usage: ./etwob 20 5
etwob() {
    if [ $# -ne 2 ]; then
        echo "Usage: etwob <integer1> <integer2>"
        return 1
    fi
    
    local a=$1
    local b=$2
    
    if [ $b -eq 0 ]; then
        echo "Error: Division by zero is not allowed"
        return 1
    fi
    
    local result=$((a / b))
    echo "The division of $a by $b is: $result"
}

# Script "etwoc" - prints the square root of two numbers
# Usage: ./etwoc 4 9
etwoc() {
    if [ $# -ne 2 ]; then
        echo "Usage: etwoc <number1> <number2>"
        return 1
    fi
    
    local a=$1
    local b=$2
    
    # Using bc for square root calculation
    local sqrt_a=$(echo "scale=2; sqrt($a)" | bc -l)
    local sqrt_b=$(echo "scale=2; sqrt($b)" | bc -l)
    
    echo "The square root of $a is: $sqrt_a"
    echo "The square root of $b is: $sqrt_b"
}

# Script "etwod" - prints the division of two real numbers
# Usage: ./etwod 2.5 1.25
etwod() {
    if [ $# -ne 2 ]; then
        echo "Usage: etwod <real_number1> <real_number2>"
        return 1
    fi
    
    local a=$1
    local b=$2
    
    # Check if second number is zero
    if [ $(echo "$b == 0" | bc -l) -eq 1 ]; then
        echo "Error: Division by zero is not allowed"
        return 1
    fi
    
    local result=$(echo "scale=6; $a / $b" | bc -l)
    echo "The division of $a by $b is: $result"
}

# Command "mycal" - calculator that accepts various arithmetic operations
mycal() {
    if [ $# -eq 0 ]; then
        echo "Usage: mycal <expression>"
        echo "Examples:"
        echo "  mycal 2+4"
        echo "  mycal 4+2"
        echo "  mycal 7/8"
        echo "  mycal 3*7"
        return 1
    fi
    
    local expression="$1"
    
    # Replace common patterns and evaluate
    case "$expression" in
        *+*)
            # Addition
            local result=$(echo "scale=6; $expression" | bc -l)
            echo "$expression = $result"
            ;;
        *-*)
            # Subtraction
            local result=$(echo "scale=6; $expression" | bc -l)
            echo "$expression = $result"
            ;;
        *\**)
            # Multiplication
            local result=$(echo "scale=6; $expression" | bc -l)
            echo "$expression = $result"
            ;;
        */*)
            # Division
            local result=$(echo "scale=6; $expression" | bc -l)
            echo "$expression = $result"
            ;;
        *)
            # Try to evaluate as-is
            local result=$(echo "scale=6; $expression" | bc -l 2>/dev/null)
            if [ $? -eq 0 ]; then
                echo "$expression = $result"
            else
                echo "Error: Invalid expression '$expression'"
                return 1
            fi
            ;;
    esac
}

# Test all functions with the examples given
echo "=== Testing etwoa (sum) ==="
etwoa 3 5

echo -e "\n=== Testing etwob (integer division) ==="
etwob 20 5

echo -e "\n=== Testing etwoc (square root) ==="
etwoc 4 9

echo -e "\n=== Testing etwod (real division) ==="
etwod 2 3

echo -e "\n=== Testing mycal (calculator) ==="
mycal "2+4"
mycal "4+2" 
mycal "7/8"
mycal "3*7"
