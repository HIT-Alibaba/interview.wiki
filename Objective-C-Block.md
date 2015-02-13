Block 可以认为是一种匿名函数，使用如下语法声明一个 Block 类型：

    return_type (^block_name)(parameters)


例如：

    double (^multiplyTwoValues)(double, double);

Block 字面值的写法如下：

    ^ (double firstValue, double secondValue) {
        return firstValue * secondValue;
    }

上面的写法省略了返回值的类型，也可以显式地指出返回值类型。