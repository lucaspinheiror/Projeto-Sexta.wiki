*** Test Cases ***
Cadastro De Idoso
    Open Browser    http://localhost:5173    chrome

    Input Text    id=nome-idoso      João Silva
    Input Text    id=idade-idoso     70
    Input Text    id=altura-idoso    170
    Input Text    id=peso-idoso      75
    Input Text    id=senha-idoso     123456

    Click Button    Cadastrar

    Location Should Contain    tela-principal

    Close Browser