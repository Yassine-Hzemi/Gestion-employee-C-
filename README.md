# Hospital staff management in C++

An object-oriented C++ exercise that models hospital staff and computes their bonuses.

## Class design

```
employe
├── medecin             (doctor)
│   └── chirurgien      (surgeon: hours and operations)
└── administration      (office hours)
chefservice             head of department, inherits from administration and medecin
```

It practises inheritance, multiple inheritance and method overriding.

## Run it

```bash
g++ main.cpp -o staff
./staff
```

You can also open `25.cbp` in Code::Blocks.

## Author

**Yassine Hzemi**, AI and Data Engineer. [LinkedIn](https://www.linkedin.com/in/yassine-hzemi/)
