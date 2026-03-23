# 18.-Unexpected
# Unexpected

import unittest
import math

def get_sqrt(n):
    return math.sqrt(n)

def divide(a, b):
    return a / b

class TestUnexpected(unittest.TestCase):

    def test_get_sqrt(self):
        result = get_sqrt(144)
        self.assertEqual(result, 12)

    def test_get_sqrt_negative_raises_value_error(self):
        with self.assertRaises(ValueError):
            get_sqrt(-1)

    def test_divide_normal(self):
        result = divide(144, 12)
        self.assertEqual(result, 12)

    def test_divide_by_zero_raises_zero_division_error(self):
        with self.assertRaises(ZeroDivisionError):
            divide(10, 0)

if __name__ == '__main__':
    unittest.main()
