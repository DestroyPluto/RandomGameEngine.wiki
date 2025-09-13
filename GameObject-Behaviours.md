Gameobjects, which are a base class of Entities, contain a Behaviour object that defines the initialize and update functions of the GameObject.
Behaviours need to be registered in BehaviourManager.cpp
Behaviours should publicly extend Behaviour.h, and be contained inside the Client Library.