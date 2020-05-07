glGenBuffers(number_of_VBOs_to_declare, ptr_to_array_of_uints_used_to_store_VBO_handles): Use to declare a VBO's.

glGenVertexArrays(number_of_VAOs_to_declare, ptr_to_array_of_uints_used_to_store_VAO_handles): Use to declare VAO's.

Binding and OpenGL contexts: to simplify, a context is like an instance with methods and member variables. Binding functions switch between current member variables to define which one will be operated on by the next method calls.
[src: https://stackoverflow.com/questions/9758884/concept-behind-opengls-bind-functions]

