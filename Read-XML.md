
    Linac linac;
    //createElements(linac);
    file<> xmlFile("zzz.xml");
    xml_document<> doc;
    doc.parse<0>(xmlFile.data());
    std::vector<int> v;
    xml_node<> *root_node = doc.first_node();

    //Bucle que recorre los nodos Elementos
    for (xml_node<> *node = root_node->first_node(); node; node = node->next_sibling()){
      string nodeName= node->name();
    // Cuando encuentra un nodo elemento se hace un if para poder acceder dentro del elemento
      if(nodeName=="Element"){
    // Vector que contiene los string de (name, parametros, simulacion)
        std::vector<string> vectorInfo;
    // Vector que contendrá los parametros double una vez que
    // se haga la tranformación string->double
        std::vector<double> parameters;
    // Bucle que accede a los hijos del nodo Elemento
        for (xml_node<> *nodechild = node->first_node(); nodechild;
          nodechild = nodechild->next_sibling()){
      //    std::cout << nodechild->name()<< ": " << nodechild->value() << '\n';
      //    string child_node_name = nodechild->name();
          string child_node_value = nodechild->value();
          vectorInfo.push_back(child_node_value);
        }

        string values="";

      // Bucle que desglosa los parametros del string y los almacena en parameters[] como double.
        for (size_t i = 0; i < vectorInfo[1].size(); i++) {
          if (vectorInfo[1][i] ==';'){
            parameters.push_back(atof(values.c_str()));
            values="";
          } else{
          values+=vectorInfo[1][i];
          }
        }

        if (vectorInfo[0]=="Dipole"){
          Dipole dipole(parameters, vectorInfo[2]);
          linac.addDipole(dipole);
        } else if(vectorInfo[0]=="Quadrupole"){
          Quadrupole quadrupole(parameters, vectorInfo[2]);
          linac.addQuadrupole(quadrupole);
        }
      }
    }

//Chequeo de que se han creado los dipolos correctamente
    for (auto& d: linac.dipoles){
       std::cout << d.m_name << '\n';
       std::cout << d.str_parameters << '\n';
       std::cout <<  d.simulation_type << '\n';
       std::cout << '\n';
    }
    for (auto& q: linac.quadrupoles){
       std::cout << q.m_name << '\n';
       std::cout << q.str_parameters << '\n';
       std::cout << q.simulation_type << '\n';
       std::cout << '\n';
    }
