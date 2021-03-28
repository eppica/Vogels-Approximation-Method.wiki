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

| - | - |
| - | - |

The purpose of this case study is to determine the lowest total transport cost for orders to be delivered to the ordering cities, also indicating which CD will be left over after all deliveries. 