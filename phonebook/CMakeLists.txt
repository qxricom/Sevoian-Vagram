cmake_minimum_required(VERSION 4.0)
project(phonebook)

set(CMAKE_CXX_STANDARD 20)

add_executable(phonebook main.cpp
        contact.h
        phone_book.h
        utility.h
        phone_book.cpp
        contact.cpp
        utility.cpp)
