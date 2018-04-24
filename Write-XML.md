  Linac linac;
    createElements(linac);
    xml_document<> doc;
    xml_node<>* decl = doc.allocate_node(node_declaration);
    decl->append_attribute(doc.allocate_attribute("version", "1.0"));
    decl->append_attribute(doc.allocate_attribute("encoding", "UTF-8"));
    doc.append_node(decl);



    xml_node<> *elements = doc.allocate_node(node_element, "Elements");
    doc.append_node(elements);

    for (auto& d: linac.dipoles){
       xml_node<> *element = doc.allocate_node(node_element, "Element");
       elements->append_node(element);

       xml_node<> *name = doc.allocate_node(node_element, "Name",d.m_name.c_str());
       element->append_node(name);
       xml_node<> *parameters = doc.allocate_node(node_element, "Parameters",d.str_parameters.c_str());
       element->append_node(parameters);
       xml_node<> *simulation = doc.allocate_node(node_element, "Simulation",d.simulation_type.c_str());
       element->append_node(simulation);
    }
     for (auto& q: linac.quadrupoles){
        xml_node<> *element = doc.allocate_node(node_element, "Element");
        elements->append_node(element);

        xml_node<> *name = doc.allocate_node(node_element, "Name",q.m_name.c_str());
        element->append_node(name);
        xml_node<> *parameters = doc.allocate_node(node_element, "Parameters",q.str_parameters.c_str());
        element->append_node(parameters);
        xml_node<> *simulation = doc.allocate_node(node_element, "Simulation",q.simulation_type.c_str());
        element->append_node(simulation);
    }

    std::ofstream myfile;
    myfile.open ("zzz.xml");
    myfile << doc;
}
