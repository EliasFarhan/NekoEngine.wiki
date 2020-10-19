The ECS (Entity Component System) implementation of the Neko Engine is defined by two main classes:
* Entity Manager (_engine/entity.h_) that has the responsability to know which entity is created and which components it has.
* Component Manager (_engine/component.h_) that stores the components of a same type and sort of manages them as a System.

## Entity Manager
An Entity is a simple Index (std::uint32_t) and the EntityManager has the responbility to know what components the entity has. It dows that with an EntityMask (std::uint32_t) and with some simple bitwise operations.
The Entity Manager class is declared in the header _engine/entity.h_ with several useful methods:
* `Entity CreateEntity(Entity entity = INVALID_ENTITY);`
This function is used to create a new Entity and it puts an EMPTY component such that the EntityManager does not think that the new Entity is destroyed!
* `bool HasComponent(Entity entity, EntityMask componentType);`
This method is used to know which component an entity has. Because component registration bitwised with an EntityMask, it can be used to know if an Entity has several components in one call:

```C++
    //CHeck if entity has a SPRITE2D component as well as a TRANSFORM2D
    if(entityManager_.get().HasComponent(entity, 
			EntityMask (ComponentType::SPRITE2D) | 
			EntityMask(ComponentType::TRANSFORM2D)))
```

* `void AddComponentType(Entity entity, EntityMask componentType)`
This method is automatically used by the ComponentManager when adding a new component.

## Component Manager
There are different kinds of ComponentManager in Neko (SpriteManager, TransformManager). The basic ones are defined in the _engine/component.h_ header. The base template class ComponentManager has several useful methods:
* `void AddComponent(Entity entity);` 
This method is used to register the component type into the EntityManager.
* `void DestroyComponent(Entity entity);`
This method removes the component from the EntityManager.
* `void SetComponent(Entity entity, const T& component);`
This method sets a new value for the component of the entity (it does not register the component to the EntityManager though!). Typically, it is used in conjonction with GetComponent:
```C++
        //Copy the player character component of playerEntity
        auto playerCharacter = GetComponent(playerEntity);
        //Updating the new copy
        playerCharacter.shootingTime += dt.count();
        //Copying the value back into the Player Character Component Manager
        SetComponent(playerEntity, playerCharacter);

```
* `const T& GetComponent(Entity entity)`
This method gives a const access to a component. It can also be used to copy the value like in the previous example.
## Creating a new Component Manager
When working a new game it is often needed to add new component type. We will go step by step with a simple PlayerCharacter Component Manager:
1. Defining the component type, typically use a struct to be able to access the elements of the component directly (in pure ECS it is advised not to add function to component).
```C++
struct PlayerCharacter
{
    float shootingTime = 0.0f;
    net::PlayerInput input = 0;
    net::PlayerNumber playerNumber = net::INVALID_PLAYER;

};
```
2. Defining the component EntityMask using the Neko ComponentType:
```C++
namespace neko::asteroid
{
enum class ComponentType : EntityMask
{
    PLAYER_CHARACTER = static_cast<EntityMask>(neko::ComponentType::OTHER_TYPE),
// [...] Rest of the code
```
3. Defining the PlayerCharacterManager class using the template base class ComponentManager:
```C++
class PlayerCharacterManager : public ComponentManager<PlayerCharacter, EntityMask(ComponentType::PLAYER_CHARACTER)>
{
//[...] Rest of the code
```
4. All good! You can now use your ComponentManager with all the methods listed above!
 