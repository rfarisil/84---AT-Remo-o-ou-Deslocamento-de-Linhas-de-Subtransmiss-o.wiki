

![cópia-banner-com logos](https://user-images.githubusercontent.com/124386955/217047565-a1d57d76-213f-4bda-ae65-3525348371dd.png)


##  1.2 Escolher Serviço 

*O frontend irá selecionar o serviço que deseja realizar, neste caso será alimentado o json com a informação: "cd_Classificacao":70*

## 1.3 Dados do Solicitante 

*Iremos informar os dados do solicitante, iniciando pelo endpoint (/api/parceironegocio/consultar/{documento}/{tipodocumento}) para validar o tipo de documento e se o mesmo está válido*


![image](https://user-images.githubusercontent.com/124386955/228866009-1a2b7177-d1e3-4901-8aef-73afecae39d3.png)

*Posteriormente iremos validar a atividade econômica no endpoint (/api/criarprojeto/consultaratividadeeconomica)*

![image](https://user-images.githubusercontent.com/124386955/228866381-2f0f13ae-20a7-442a-b7ea-fede6ba4cab4.png)

*E na sequência sua natureza jurídica no endpoint (/api/criarprojeto/consultarnaturezajuridica)*

![image](https://user-images.githubusercontent.com/124386955/228866541-537f11fc-71fc-472a-9e7c-ee9cb41ae59a.png)




##  1.4 Dados do Local da Remoção / Deslocamento 

*Iremos alimentar o json com os dados do local de remoção/Deslocamento, após iremos realizar um post nos endpoints (/api/criarProjeto/validarprojeto)*

![image](https://user-images.githubusercontent.com/124386955/228866690-64b01f18-6fc8-497b-a25f-88c0dfb92798.png)

*Depois iremos bater no endpoint (/api/criarprojeto)*

![image](https://user-images.githubusercontent.com/124386955/228866821-d9ce20cb-6049-4a17-a632-2ce01d2e541f.png)



### Clique para Expandir Lista JSON
<details><summary>Expandir</summary>
<p>


```
{

    "vl_Demanda": 70,
    "Email_Profissional_Responsavel" : "teste@teste.com",
    "vl_Trafo": 88,
    "cd_Classificacao": 84,
    "ds_Titulo": "TESTE 84 - REVISAO",
    "vl_Carga_Total_Projetada": 70,
    "id_Finalidade_Uso": 976,
    "cd_Profissional_Responsavel": 359,
    "Cd_Tensao_Fornecimento": 829,
    "Vl_Potencia_Gerador": 80,
    "enderecoInstalacao": {
        "eIgualEnderecoCliente": true,
        "nr_Cep": "49067170",
        "nm_Logradouro": "Travessa M",
        "nm_Bairro": "Porto D'Antas",
        "nm_Distrito": "ANTONIO PRADO",
        "nr_Imovel": "241",
        "uf": "RS",
        "ds_Referencia": "MURO ALTO",
        "ds_Localizacao": "MURO ALTO VERDE",
        "cd_municipio": 4300802    },
  "enderecoCliente": {
    "nr_Cep": "14080470",
    "nm_Logradouro": "R VICENTE GOLFETO",
    "nm_Bairro": "JD NOVA ALIANCA",
    "nr_Imovel": "363",
    "ds_Localizacao": "U",
    "cd_Aer": "CAM001",
    "cd_Segmento": 5,
    "cd_Logradouro": 824038,
    "cd_Bairro": 69711,
    "cd_Municipio": 3543402,
    "ds_Latitude": "-10.10",
    "ds_Longitude": "-10.10",
    "Cd_Tipo_complemento": "",
    "Ds_Complemento": ""
  },
   
    "enderecoCorrespondencia": {
        "eIgualEnderecoCliente": true    },
    "projetoInformacoesAdicionais": {
        "fg_Ligacao": false,
        "nr_Atividade_Analise_Previa": null,
        "fg_necessita_analise_previa": true,
        "servico_Desejado_Id": 7,
        "latitude": "-10,879539",
        "longitude": "-37,079647",
        "potencia_Gerador": "88",
        "ds_Outro_Email_Contato": "string",
        "cd_Ccee": "string",
        "qtd_Dias_Validacao": 0,
        
        "nr_Medidor_Vizinho": "string",
        "fg_Possui_Uc_Fatuaramento_Iluminacao": true,
        "fg_Alte_Cadastro_Ilumi_Exist_Ou_Cadas_Nova_Ilumi": true,
        "fg_Utilizar_Mesmo_Endereco_Uc_Faturamento": true,
        "fg_Neces_Ext_Da_Rede_Distri_Para_Conectar_Ilum": true,
        "nm_Detalhes_Solicitacao": "SOLCITACAO DE TESTE",
        "id_Finalidade_Solic": 2,
        "cd_Operacao_Gerador": 1,
        "cd_Tipo_Informacao_Desejada": 1    },
    "cliente": {
        "tipoPessoa": 1,
        "nomeCliente": "Benício",
        "sobrenomeCliente": "Lucca Santos",
        "cnpj": "32819196000137",
        "dataNascimento": "03/01/1969",
        "telefone": "7936053116",
        "celular": "79994573865",
        "email": "benicio_santos@live.ca"    },
     "contatoComercial": {
    "eIgualResponsavelLegal": true  },
    "instalacaoSap": {
     "tensaoFornecimento": "380",
     "possuiGD": "true",
     "faseamento": "3",
     "potenciaGD": 300,
     "possuiMedidorInstalado": "true",
      "ds_CargaAtual": "400",
    "ds_DemandaAtual": "400"  },
  "fg_Conexao": false,
  "id_Subclasse": 1}
```

</p>
</details>


##  1.5 Anexar arquivos 

*Nesta etapa devemos anexar os arquivos (/api/arquivos/salvararquivo) solicitados na EF, conforme os prints*

![image](https://user-images.githubusercontent.com/124386955/228867453-b5d67fe3-3439-4255-a26a-ba36f0ce1bfa.png)

![image](https://user-images.githubusercontent.com/124386955/228867530-ae49fd17-749d-4e01-9a1b-6496825aecbc.png)

*Após os anexos serem adicionados, devemos finalizar o projeto no endpoint (/api/finalizarprojeto?codigoProjeto={codigoProjeto})*

![image](https://user-images.githubusercontent.com/124386955/228867736-0841342c-e4ec-43c3-8696-d4e943e3b45f.png)






🔎
#### [ESPECIFICAÇÃO FUNCIONAL](https://everisgroup.sharepoint.com/sites/CPFL-ProjetoModernizaoPP/Documentos%20compartidos/Forms/AllItems.aspx?ct=1674129895118&or=Teams%2DHL&ga=1&noAuthRedirect=1&OR=Teams%2DHL&CT=1675966514137&clickparams=eyJBcHBOYW1lIjoiVGVhbXMtRGVza3RvcCIsIkFwcFZlcnNpb24iOiIyNy8yMzAxMDEwMDkxMyIsIkhhc0ZlZGVyYXRlZFVzZXIiOmZhbHNlfQ%3D%3D&id=%2Fsites%2FCPFL%2DProjetoModernizaoPP%2FDocumentos%20compartidos%2FGeneral%2F3%20%2D%20Execu%C3%A7%C3%A3o%2F1%20%2D%20Funcional%2F84%20%2D%20AT%20%2D%20Remo%C3%A7%C3%A3o%20ou%20Deslocamento%20de%20Linhas%20de%20Subtransmiss%C3%A3o&viewid=2f393e46%2Dbc93%2D424d%2D81ed%2Da26e5ea5fd2c)
______________________________________________________________________________
