Welcome to the Kondense wiki!

Here are some articles we found useful:
https://www.gamasutra.com/blogs/MichaelKissner/20151027/257369/Writing_a_Game_Engine_from_Scratch__Part_1_Messaging.php
while(isRunning)
{
   Input->readInput();
   isRunning = GameLogic->doLogic();
   Camera->update();
   World->update();
   GUI->update();
   AI->update();
   Audio->play();
   Render->draw();
}
