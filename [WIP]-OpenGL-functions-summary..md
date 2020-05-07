**glGenBuffers**(**number_of_VBOs_to_declare**, **ptr_to_array_of_uints_used_to_store_VBO_handles**): Use to declare a VBO's.

**glGenVertexArrays**(**number_of_VAOs_to_declare**, **ptr_to_array_of_uints_used_to_store_VAO_handles**): Use to declare VAO's.

**Binding and OpenGL contexts**: to simplify, a context is like an instance with methods and member variables. Binding functions switch between current member variables to define which one will be operated on by the next method calls.
[src: https://stackoverflow.com/questions/9758884/concept-behind-opengls-bind-functions]

**glBindVertexArray**(**handle_to_VAO_to_make_current**): Use this to define on what VAO to perform the following function calls.

**glBindBuffer**(**type_of_data_contained_in_buffer**, **handle_to_VBO**): Defines how a particular VAO's VBO's data is to be interpreted by OpenGL. The current VAO is to be set current via glGenVertexArrays() before call to glBindBuffer().
* **GL_ARRAY_BUFFER**: Data is a VBO (by value).
* **GL_ATOMIC_COUNTER_BUFFER**: Data is an atomic counter. (Note: Q: by value or by reference?)
* **GL_COPY_READ_BUFFER**: Data is a ptr to beginning of data to copy (Note: UNSURE).
* **GL_COPY_WRITE_BUFFER**: Data is a ptr to beginning of destination array where to copy source data (Note: UNSURE).
* **GL_DISPATCH_INDIRECT_BUFFER**: (Note: TODO)
* **GL_DRAW_INDIRECT_BUFFER**: (Note: TODO)
* **GL_ELEMENT_ARRAY_BUFFER**: Data is a EBO (by value).
* **GL_PIXEL_PACK_BUFFER**: (Note: TODO)
* **GL_PIXEL_UNPACK_BUFFER**: Data is a ptr to texture (by reference).
* **GL_QUERY_BUFFER**: (Note: TODO)
* **GL_SHADER_STORAGE_BUFFER**: (Note: TODO)
* **GL_TEXTURE_BUFFER**: Data is a texture (by value).
* **GL_TRANSFORM_FEEDBACK_BUFFER**: (Note: TODO)
* **GL_UNIFORM_BUFFER**: (Note: TODO)

**OpenGL buffer objects, binding and their names**: a buffer object is composed of three parts.
* A handle (referred to as a "**name**" in khronos documentation) which the user can use to refer to a particular buffer. 
* A contiguous array in memory that holds the data of the buffer (ex: vertices of a triangle).
* A "**target**" such as GL_ARRAY_BUFFER: an enum that specifies how the data in the buffer is to be interpreted.

"Binding" a buffer is the act of setting the "target" value so that OpenGL is able to interpret data in the buffer. By default it is 0. This means that the buffer object isn't bound, meaning it cannot be interpreted.
A buffer object can be bound multiple times to different targets but doing so overwrites the previous value of "target".
[src: https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glBindBuffer.xhtml]