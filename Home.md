Vogel's approximation Method is an application developed for an assignment of a Linear Programming class, with the goal of determine solutions for linear problems using the Vogel's approximation method to the Transport Problem.

## The Transport Problem

A company received orders for Silver Carburetors from its traveling salesmen to different cities in the states of the Southeast region of Brazil.
<table>
  <tr>
    <th colspan="2">Orders</th>
  </tr>
  <tr>
    <th>Cities</th>
    <th>Quantity</th>
  </tr>
    <tr>
    <td>Angra dos Reis</td>
    <td>289</td>
  </tr>
    <tr>
    <td>Belford Roxo</td>
    <td>335</td>
  </tr>
    <tr>
    <td>Campos dos Goytacazes</td>
    <td>319</td>
  </tr>
    <tr>
    <td>Cariacica</td>
    <td>268</td>
  </tr>
    <tr>
    <td>Contagem</td>
    <td>314</td>
  </tr>
    <tr>
    <td>Duque de Caxias</td>
    <td>812</td>
  </tr>
    <tr>
    <td>Guarulhos</td>
    <td>1253</td>
  </tr>
    <tr>
    <td>Linhares</td>
    <td>276</td>
  </tr>
  <tr>
    <td>Mauá</td>
    <td>345</td>
  </tr>
  <tr>
    <td>Niterói</td>
    <td>482</td>
  </tr>
  <tr>
    <td>Nova Iguaçu </td>
    <td>831</td>
  </tr>
  <tr>
    <td>Osasco</td>
    <td>630</td>
  </tr>
  <tr>
    <td>Ribeirão Preto </td>
    <td>833</td>
  </tr>
  <tr>
    <td>Rio de Janeiro</td>
    <td>1461</td>
  </tr>
  <tr>
    <td>Santo André </td>
    <td>962</td>
  </tr>
  <tr>
    <td>São Bernardo do Campo</td>
    <td>605</td>
  </tr>
  <tr>
    <td>São Gonçalo </td>
    <td>829</td>
  </tr>
  <tr>
    <td>São José dos Campos</td>
    <td>572</td>
  </tr>
  <tr>
    <td>São Paulo </td>
    <td>1959</td>
  </tr>
  <tr>
    <td>Serra</td>
    <td>481</td>
  </tr>
  <tr>
    <td>Sorocaba</td>
    <td>333</td>
  </tr>
  <tr>
    <td>Uberaba</td>
    <td>998</td>
  </tr>
  <tr>
    <td>Vila Velha</td>
    <td>390</td>
  </tr>
  <tr>
    <td>Vitória</td>
    <td>251</td>
  </tr>
</table>

The company has 5 distribution centers, where its products are stored: 

<table>
  <tr>
    <th colspan="2">Offer</th>
  </tr>
  <tr>
    <th>Distribution Center</th>
    <th>Inventory</th>
  </tr>
    <tr>
    <td>Belo Horizonte</td>
    <td>6500</td>
  </tr>
    <tr>
    <td>Governador Valadares</td>
    <td>2100</td>
  </tr>
   <tr>
    <td>Juiz de Fora</td>
    <td>4400</td>
  </tr>
   <tr>
    <td>Montes Claros</td>
    <td>2300</td>
  </tr>
   <tr>
    <td>Uberlândia</td>
    <td>1700</td>
  </tr>
</table>

Carburettor delivery is outsourced. The Largest Names of Alternative Transport charge to carry out each delivery the unit price that varies according to the distance traveled: 

<table>
        <tr>
            <th colspan='6'>Transport Cost Table (unit)</th>
        </tr>
        <tr>
            <td></td>
            <th>Belo Horizonte</th>
            <th>Gov. Valadares</th>
            <th>Juiz de Fora</th>
            <th>Montes Claros</th>
            <th>Uberlândia</th>
        </tr>
        <tr>
            <th> Angra dos Reis </th>
            <td> 27,65 </td>
            <td> 35,4 </td>
            <td> 14,95 </td>
            <td> 48,6 </td>
            <td> 47,5 </td>
        </tr>
        <tr>
            <th> Belford Roxo </th>
            <td> 21,7 </td>
            <td> 29,4 </td>
            <td> 9 </td>
            <td> 42,6 </td>
            <td> 47,9 </td>
        </tr>
        <tr>
            <th> Campinas </th>
            <td> 29 </td>
            <td> 4,8 </td>
            <td> 26,4 </td>
            <td> 48,65 </td>
            <td> 24,9 </td>
        </tr>
        <tr>
            <th> Campos dos Goytacazes </th>
            <td> 23,8 </td>
            <td> 23,1 </td>
            <td> 15,15 </td>
            <td> 44,3 </td>
            <td> 50 </td>
        </tr>
        <tr>
            <th> Cariacica </th>
            <td> 25,75 </td>
            <td> 18,3 </td>
            <td> 23,7 </td>
            <td> 26,75 </td>
            <td> 41,85 </td>
        </tr>
        <tr>
            <th> Contagem </th>
            <td> 1 </td>
            <td> 17,75 </td>
            <td> 13,2 </td>
            <td> 20,45 </td>
            <td> 26,1 </td>
        </tr>
        <tr>
            <th> Duque de Caxias </th>
            <td> 20,95 </td>
            <td> 28,7 </td>
            <td> 8,25 </td>
            <td> 33,75 </td>
            <td> 48,5 </td>
        </tr>
        <tr>
            <th> Guarulhos </th>
            <td> 28,6 </td>
            <td> 43,95 </td>
            <td> 23,1 </td>
            <td> 48,5 </td>
            <td> 30,1 </td>
        </tr>
        <tr>
            <th> Linhares </th>
            <td> 29,05 </td>
            <td> 14,7 </td>
            <td> 29,85 </td>
            <td> 39,2 </td>
            <td> 55,85 </td>
        </tr>
        <tr>
            <th> Mauá </th>
            <td> 30,6 </td>
            <td> 46,25 </td>
            <td> 24,25 </td>
            <td> 50,6 </td>
            <td> 31,65 </td>
        </tr>
        <tr>
            <th> Niterói </th>
            <td> 22,3 </td>
            <td> 30 </td>
            <td> 9,5 </td>
            <td> 43,1 </td>
            <td> 49,8 </td>
        </tr>
        <tr>
            <th> Nova Iguaçu </th>
            <td> 22,05 </td>
            <td> 29,8 </td>
            <td> 9,25 </td>
            <td> 42,85 </td>
            <td> 47,6 </td>
        </tr>
        <tr>
            <th> Osasco </th>
            <td> 30,05 </td>
            <td> 45,45 </td>
            <td> 24,65 </td>
            <td> 50,05 </td>
            <td> 19,3 </td>
        </tr>
        <tr>
            <th> Ribeirão Preto </th>
            <td> 25,8 </td>
            <td> 41,2 </td>
            <td> 31,5 </td>
            <td> 41,05 </td>
            <td> 14 </td>
        </tr>
        <tr>
            <th> Rio de Janeiro </th>
            <td> 22,2 </td>
            <td> 29,25 </td>
            <td> 9,1 </td>
            <td> 42,8 </td>
            <td> 49,5 </td>
        </tr>
        <tr>
            <th> Santo André </th>
            <td> 30 </td>
            <td> 35,75 </td>
            <td> 25,15 </td>
            <td> 50,1 </td>
            <td> 30,45 </td>
        </tr>
        <tr>
            <th> São Bernardo do Campo </th>
            <td> 29,95 </td>
            <td> 45 </td>
            <td> 25,3 </td>
            <td> 49,9 </td>
            <td> 30,35 </td>
        </tr>
        <tr>
            <th> São Gonçalo </th>
            <td> 22,85 </td>
            <td> 29 </td>
            <td> 9,9 </td>
            <td> 43,45 </td>
            <td> 50,15 </td>
        </tr>
        <tr>
            <th> São José dos Campos </th>
            <td> 30,4 </td>
            <td> 31,75 </td>
            <td> 19,5 </td>
            <td> 50,35 </td>
            <td> 32,45 </td>
        </tr>
        <tr>
            <th> São Paulo </th>
            <td> 29,25 </td>
            <td> 24 </td>
            <td> 23,9 </td>
            <td> 49,25 </td>
            <td> 29,5 </td>
        </tr>
        <tr>
            <th> Serra </th>
            <td> 27,2 </td>
            <td> 51 </td>
            <td> 24,4 </td>
            <td> 40,95 </td>
            <td> 27,4 </td>
        </tr>
        <tr>
            <th> Sorocaba </th>
            <td> 33,6 </td>
            <td> 23,55 </td>
            <td> 28,5 </td>
            <td> 53,35 </td>
            <td> 28,85 </td>
        </tr>
        <tr>
            <th> Uberaba </th>
            <td> 24 </td>
            <td> 39,4 </td>
            <td> 36,5 </td>
            <td> 32,9 </td>
            <td> 4,9 </td>
        </tr>
        <tr>
            <th> Vila Velha </th>
            <td> 25,45 </td>
            <td> 17,6 </td>
            <td> 22,8 </td>
            <td> 42,45 </td>
            <td> 52,9 </td>
        </tr>
        <tr>
            <th> Vitória </th>
            <td> 25,95 </td>
            <td> 17,9 </td>
            <td> 23,8 </td>
            <td> 42,15 </td>
            <td> 52,75 </td>
        </tr>
    </table>

The purpose of this case study is to determine the lowest total transport cost for orders to be delivered to the ordering cities, also indicating which CD will be left over after all deliveries. 