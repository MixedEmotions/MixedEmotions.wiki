# Test MixedEmotions Modules locally

For testing MixedEmotions modules in the Dockerhub repository it is necessary to have Docker installed on the machine.

Then the selected module can be pulled and run using Docker commands. For example:

    sudo docker pull mixedemotions/08_entity_extraction_pt
    sudo docker run -p 32769:2812 --name entities_pt -d mixedemotions/08_entity_extraction_pt

Check that it is running with

    sudo docker ps

Then test it with

    "wget http://localhost:32769/?text=Cristiano%20ronaldo%20seguir%C3%A1%20cuatro%20a%C3%B1os%20m%C3%A1s%20en%20el%20real%20madrid"
