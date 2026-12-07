Image Steganography Using C Programming

Project Overview

Image Steganography Using C is a project developed to demonstrate how confidential information can be hidden inside digital images without noticeably changing their visual appearance. Steganography is a technique of concealing secret data within an ordinary file, such as an image, audio, or video, to provide an additional layer of information security.

This project focuses on hiding and retrieving secret text messages inside BMP (Bitmap) image files using the Least Significant Bit (LSB) technique. The LSB method works by modifying the least significant bits of image pixel data to store secret information. Since only the least significant bits are modified, the changes in the original image are generally invisible to the human eye.

Objectives

The main objective of this project is to understand the practical implementation of data hiding techniques using C programming. It also helps improve knowledge of file handling, pointers, structures, memory management, and bitwise operations.

Key Features

- Encoding: Hides confidential text messages inside a BMP image.
- Decoding: Extracts the hidden message from an encoded image.
- LSB Technique: Uses Least Significant Bit manipulation to embed secret data.
- File Handling: Reads and writes image files using C file operations.
- Data Security: Provides a basic method of concealing information within an image.
- Image Preservation: Maintains the visual appearance of the original image with minimal noticeable changes.

Technologies Used

- Programming Language: C
- Image Format: BMP
- Concepts: File Handling, Pointers, Structures, Bitwise Operations and Dynamic Memory Allocation.

Working Process

The encoding process takes an input BMP image and a secret text file. The secret message is converted into binary data and embedded into the image by modifying selected least significant bits. The resulting image contains the hidden message.

During decoding, the program reads the encoded image, extracts the modified bits, reconstructs the binary data, and retrieves the original secret message.

Conclusion

This project provides practical experience in C programming and introduces the fundamentals of image steganography. It demonstrates how bitwise operations and file handling can be combined to implement a simple data-hiding application.
