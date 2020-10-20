In the Neko Engine, a Sprite is a very simple component containing a Texture:
```C++
struct Sprite
{
    Color4 color = Color4(Color::white, 1.0f); //Used to tint the sprite in the sprite shader
    TextureId textureId = INVALID_TEXTURE_ID; //Used by the TextureManager to identify the Texture
    Texture texture{};
};
using TextureName = std::uint32_t;
const TextureName INVALID_TEXTURE_NAME = 0;
struct Texture
{
    TextureName name = INVALID_TEXTURE_NAME; //OpenGL nomenclature to define a GPU Texture object
    Vec2i size;
};
```
To draw a Sprite, you require three systems: Transform2dManager, SpriteManager and TextureManager.
## Transform2dManager
A transform is a matrix (Mat4f) defining the position (Vec2f), scale (Vec2f) and rotation (degree_t) of an object. It is used in the sprite shader to put the sprite at the right place. The Transform2dManager (in _engine/transform.h_) stores all three Position2dManager, Scale2dManager and Rotation2dManager and is given to the SpriteManager as a reference in the constructor.

## TextureManager
A Texture is a special kind of objects in Neko. It is not a component, because it is not linked to an Entity and it requires to have a TextureId to get it.
The Texture Manager (in _gl/texture.h_) is not a ComponentManager and stores the TextureId of the loaded Textures. The typical use of the TextureManager is:
```C++
auto textureId = textureManager_.LoadTexture(texturePath);
//... After a while (about 100ms)
auto textureName = textureManager_.GetTexture(textureId);
```
Here is a brief description of how those two methods work:
* `TextureId LoadTexture(std::string_view path, Texture::TextureFlags flags = Texture::DEFAULT);`
This method will open the meta file of the texture file to get the TextureId (unique identifier), after checking with the internal texture cache map, if it is not already loaded, it will put it in the loading queue. Internally, the TextureManager will take all the loading texture of the queue and open their file content, decompress them (the longest part of the loading process) and then upload it to the GPU.
* `Texture GetTexture(TextureId index)`
This method will check the internal map of loaded Texture and if it can not find any with the given TextureId, it will simply return a Texture with invalid TextureName.
## SpriteManager
The SpriteManager (in _gl/sprite.h_) is a ComponentManager that stores all the Sprite components and has the responsability to update them (if a Texture is finally loaded) and to render them (it is a RenderCommandInterface that can be sent to the GraphicsManager or directly called in a Render function). To use the SpriteManager successfully, you need to call:
* `void Init()`
This method load the sprite shader used to render all the Sprites component
* `void Update(seconds dt)`
This method will gather the Texture from the TextureManager if they are loaded
* `void Render()`
This method will render the Sprite to the current Framebuffer (or the backbuffer) and must be called from the render thread (this can be done by passing the SpriteManager as a RenderCommandInterface to the GraphicsManager or by having a class containing the SpriteManager calling Render on its own Render method). 
* `void Destroy()`
This method will free all the Texture from the GPU memory. 